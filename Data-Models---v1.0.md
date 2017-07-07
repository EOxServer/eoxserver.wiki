# Overview

After some thorough investigation of various requirements and concepts, I propose a list of changes to be implemented within EOxServer. The core reasons to do so are:

1. Implement a Collection <-> Product <-> "Coverage" model (the previous "Collection" <-> "Coverage" one was simply not fine grained enough to express the complex structure of various EO products)
2. Get rid of unnecessarily complex structure to both reduce the said complexity and improve the performance
3. Get away from the "Coverage" data model (see 1.). This does *not* mean we abandon WCS, but allows us more freedom when dealing with too complex datasets and still map those to the coverages model where possible and appropriate.

## Proposed Models

The core of the proposed changes orbit around the `Collection`, `Product` and `Coverage` models. In the following section, the models will be discussed in detail.

### `Collection`

As the name implies collections are collections of data. They shall be both generic enough to group datasets of different structure, but also be specific enough to provide useful metadata about its contents and to prohibit errors early.

It shall be able to put both `Product`s and `Coverages` into a `Collection`.

A `Collection` *can* be associated with a `CollectionType`, which limits the types of `Products`/`Coverages` that can be inserted: only `Products` whose `ProductType` is within the `CollectionTypes.allowed_product_types` and similarly with `Coverages`.

A `Collection` can be associated with a `Grid`, which prohibits insertion of `Coverage`s of different `Grid`s.

*Previously known as `DatasetSeries` and `RectifiedStitchedMosaic`*

### `Product`

A `Product` is a grouping of `Coverage`s of roughly the same spatio-temporal extent. The added benefit is to group said `Coverage`s and to provide additional metadata that applies to all of them without the necessity to duplicate.

A `Product` can be inserted into any number of `Collection`s

A `Product` *can* be associated with a `ProductType`, which prohibits insertion of `Coverage`s whose `CoverageType` is part of the `ProductType.allowed_coverage_types`.

A whole Sentinel-2 SAFE container is a good example for a real-life `Product`.

*Previously `Product`s had no direct representation, but could have been portrayed as nested `DatasetSeries`*

### `ProductMetadata`

This model adds additional searchable metadata to allow refined searches (e.g: in OpenSearch)

### `Coverage`

A `Coverage` is an n-dimensional construct (2D for the time beeing) with at least one, but potentially more, sample properties. A `Coverage` is not necessarily stored as a single file: the data can be split into separate files when necessary.

A `Coverage` can be inserted into any number of `Collection`s, but can only be part of at most one `Product` (I'm not adamant on this, I just don't think that there will be a situation where a `Coverage` is added to more than one `Product`).

A `Coverage` *can* be associated with a `Grid`, in this case it also has to have its `origin` properties set, to correctly place it on the `Grid`.

A `Coverage` can be associated with a `CoverageType` structure. This allows to provide additional band-related metadata and the ability to insert it into a `Collection` or `Product` that limits insertion of `Coverage`s to that specific types.

*Previously known as `RectifiedDataset` and `ReferenceableDataset`*

### `CoverageMetadata`

`Coverage`s only have a limited amount of metadata associated (time interval and footprint, and, technically, `Grid` and `CoverageType`). This model allows for further detailed searches (used in e.g: OpenSearch)

### `Browse`

A browse references a pre-computed image for display purposes. Though technically `Raster`s themselves, there are slight differences:

 * `Browse`s do not have an own identifier
 * There is always a specific style associated (with a sensible default), for which this `Browse` shall be used

### `CollectionType`, `ProductType` and `CoverageType`

These models give metadata about the entailed raster values of the associated `Collection`, `Product`, and `Raster`.

A `Sample` portrays a single physical observed value. e.g: a certain wave-length or color-channel or similar.

The `Samples` model groups one or more `Sample` items and adds additional metadata.

The `SamplesCollection` is a set of `Samples`, to be used in `Collection`s and `Raster`s.

As stated earlier, only `Raster`s have to have a linked `Samples`, for all other models, this is optional (but beneficial for various reasons; I'll go into more detail below).

*Previously known as `Band` and `RangeType` (no direct representation of `SamplesCollection`)*

### `Grid`

This model represents an n-dimensional (but limited to 2D for now) grid for georeferencing data. It consists of information about the used CRS and resolution.

*Previously known as `Extent`/`Projection`*

### `BrowseType`

This model is linked with a `ProductType` to add information how to translate the values to an RGB view. For starters, this will just be selection of the used red, green and blue bands with a scaling value, but using color expression based syntax and color scales are thinkable as-well.

*This was previously known as `WMSRenderOptions` in the `services` app, but had some slight differences*

### `MaskType`

This model is used to denote the presence and some rendering hints for vector- and bitmasks. Besides from the name of the mask type (like 'clouds', 'snow', 'validity'), a default color and mechanism (mask "in" or "out") can be specified.

***

## Relation between the new models and the services:

### WCS (*not* EO-WCS)

For plain WCS there is little change with the exception that `Coverage`s with a  `Grid` will be advertised in `GetCapabilities` and rendered in `GetCoverage`.

### EO-WCS

#### GetCapabilities

`Collection`s will be advertised in the `GetCapabilities` as `DatasetSeries`.

`Product`s are not advertised (we could think of a `visible` flag; then they could be advertised as `DatasetSeries`)

`Coverage`s are not advertised (we could also use a `visible` flag, then the `Coverage` is advertised either as a `RectifiedDataset` or `ReferenceableDataset`, depending on whether or not it is associated with a `Grid`)

#### DescribeCoverage/GetCoverage

Only works for `Coverage`s, with no notable changes to the currently implemented solution.

#### DescribeEOCoverageSet

As we have already established, `Collection`s are either `DatasetSeries` or `RectifiedStitchedMosaic`s, so using an identifier referencing a `Collection` will include all `Product`s as sub-`DatasetSeries` and all `Coverage`s (either directly associated or via its `Product`s) are displayed as `RectifiedDataset`s/`ReferenceableDataset`s (depending on the prevalence of a `Grid`).

Similarly, using an id for a `Product` will result in a list of all `Coverage`s as datasets.

When used with ids referencing a `Coverage`, there is no change.

### EO-WMS

#### GetCapabilities

In the capabilities document, all `Collection`s are displayed as separate `<Layer>` tags, with an associated time interval.

When a `SamplesCollection` is associated with the `Collection`, then a nested `<Layer>` is added with the "\_BANDS"-postfix. Inside, a `<Dimensions>` tag is added where the `Sample`-names (or wavelengths, if available) are listed.

When the `Collection` is associated with a `SamplesCollection`, for each linked `RasterRenderStyle` and `MaskRenderStyle`, a nested `<Layer>` is added with the postfix of the styles name.

In order to keep the size of the capabilities document sane, `Product`s and `Raster`s are not advertised as layers by default (we could introduce a `visible` flag here as-well).

#### GetMap

The behavior of `GetMap` depends on a variety different parameters:

 * The referenced objects type (`Collection`, `Product`, `Raster`)
 * The used postfix (e.g: "\_BANDS")
 * The used `dim_bands`/`dim_wavelength` parameter
 * The used `style` parameter

| Type         | Postfix    | Behavior |
|--------------|------------|----------|
| `Collection` | *none*     | When there is a default `RasterRenderStyle`, then all `Product`s `Browse`s of that style will be rendered. All `Product`s that do not have such a `Browse`, the actual `Raster`s will be accessed and rendered accordingly (this also happens for `Raster`s not part of a `Product`). |
| `Collection` | _< style > | The same as above, but instead of the default style, the named `RasterRenderStyle` is used |
| `Collection` | _< mask >  | The `MaskRenderStyle` of the given name is used to determine what `Raster` masks are used and how they are rendered. The style parameter may be passed to indicate the desired color |
| `Collection` | _BANDS     | Here, the `Raster`s will always be directly accessed (no `Browse`s used). |
| `Collection` | _OUTLINES  | In this case the footprints of all `Product`s and `Raster`s not in `Product`s are rendered (again, the style parameter indicates the color) |
| `Product`    | *none*     | Similar to a whole `Collection`, just using the single `Product`. |
| `Product`    | _< style > | Similar to a whole `Collection`, just using the single `Product`. |
| `Product`    | _< mask >  | Similar to a whole `Collection`, just using the single `Product`. |
| `Product`    | _BANDS     | Similar to a whole `Collection`, just using the single `Product`. |
| `Product`    | _OUTLINES  | Similar to a whole `Collection`, just using the single `Product`. |
| `Raster`     | *none*     | When there is a default `RasterRenderStyle`, this will be used to render the raster. |
| `Raster`     | _< style > | The `Raster` will be rendered according to the `RasterRenderStyle` of that name. |
| `Raster`     | _< mask >  | The `Raster`s mask of that name will be rendered according to the `MaskRenderStyle` of that name. |
| `Raster`     | _BANDS     | The selected bands of the `Raster` will be used as either gray or red, green and blue colors. |
| `Raster`     | _OUTLINES  | The footprint will be drawn (using the style parameter as color hint). |

### Plain HTTP endpoints

Direct download view for Browse Images

### OpenSearch

The initial OSDD provides URLs (for various formats, such as ATOM, RSS, JSON) that, once invoked, result in search results listing `Collection`s. Among other metadata, each item provides a URL to a `Collection` specific OSDD which in turn provides URLs for the aforementioned formats.

These search URLs yield search result documents where each item refers to either a `Product` or `Raster` (that is in turn not part of a `Product`). `Raster`s inside of a `Product` are not expanded to result items themselves.

The links included for each item are:

 * A link to the same item in the same format (self reference)
 * A link to the default WMS view of the `Product`/`Raster`
 * For each `RasterRenderStyle` and `MaskRenderStyle`, a link the associated WMS view
 * For Products:
  * A link to a `DescribeEOCoverageSet` for that `Product`
  * For each entailed `Raster` a `GetCoverage` URL

***

## Consideration of Projects using EOxServer

Previously, it was possible to easily sub-class EOxServer models to add additional fields to the models and using `.cast()` to retrieve the actual model. Sub-classing is still possible (though, just adding a model and reference the `Collection`, `Product` or `Raster` is valid too), but the `.cast()` method will disappear. The reason is, that it is not required anymore (the models are now more concise) and it removes a considerable performance detriment (using `.cast()` would almost always hit the DB, and this for a single record).


## Changes in detail (and design decisions):

* Remove `RectifiedStitchedMosaic`:
  - Was not really used, can be substituted with `Collections` with both `Samples` and `Grid` set.
* Remove `DatasetSeries`:
  - There never was any added value anyhow, and now, a `DatasetSeries` is becoming an abstract concept, but more on that below.
* Remove `RectifiedDataset` and `ReferenceableDataset`:
  - Both can be abstracted by a `Raster` with a `Grid` set or not

* Rename `Coverage` to `Raster` (I am open for other opinions; `Dataset` would be an alternative but seems to be associated with too many other concepts)

* Add `SamplesCollection` model
  - Shall act as a collection for `Samples`, usage for e.g: to quickly check whether or not a `Raster` can be added to a `Collection` or to summarize all available "Bands" of a `Collection`.

* Rename `RangeType` to `Samples`
  - Add nullable FK to `SamplesCollection`

* Rename `Band` to `Sample`
  - Add nullable `wavelength` field

* Changes to `Collection`:
  - disallow nesting of `Collection`s:
    the nesting feature was never really used, made the code complicated and querying slow (it was impossible to get all records for an arbitrarily nested collection)
  - Add nullable (thus optional) link to `SampleCollection` (see below, necessary to quickly see what `Samples` (before `RangeTypes`) are allowed in this collection).
  - Add nullable link to `Grid`: when the `Grid` is set, only rasters with that grid can be added
  - Inherit from `backends.Dataset` to allow to add metadata files to the collection itself

* Introduce model `Grid` as a combination of `Projection` and `Extent`
