# EOxServer is a server for Earth Observation (EO) data

EOxServer's mission: *_To provide an Open Source software framework to ease the online provision of big Earth Observation data archives via Open Standard services for efficient exploitation by users._*

* Open Source:                         MIT-style license
* software framework:                  Entirely based on Open Source (Python, MapServer, Django, GDAL, etc.)
* ease online provision:               Admin GUI and command line data registration
* big Earth Observation data archives: Operators register existing raster data archives
* Open Standard services:              Open in the sense of freely available; Open Geospatial Consortium (OGC); WMS, WCS, EO-WMS, EO-WCS
* efficient exploitation by users:     User defined sub-setting; view and download

**[[Download EOxServer|Download]]**

**[EOxServer Documentation](http://eoxserver.org/doc/en/) ([pdf](https://eoxserver.org/export/2523/downloads/EOxServer_documentation-0.3.0.pdf))**

**[EOxServer Demonstration](http://eoxserver.org/demo_stable) ([Explanations](http://eoxserver.org/doc/en/users/demonstration.html))**

**[EOxServer Mailing Lists](http://eoxserver.org/doc/en/users/mailing_lists.html)**

**[EOxServer included in](http://live.osgeo.org/en/overview/eoxserver_overview.html) [OSGeo-Live DVD](http://live.osgeo.org/en/index.html)**

Work on EOxServer has been partly funded by the [European Space Agency (ESA)](http://www.esa.int/esaMI/ESRIN_SITE/) in the frame of the [HMA-FO](http://wiki.services.eoportal.org/tiki-index.php?page=HMA-FO) and [O3S](http://wiki.services.eoportal.org/tiki-index.php?page=O3S) projects.
[![HMA Logo](https://raw.github.com/wiki/EOxServer/EOxServer/images/HMA_Logo.jpg)](http://rssportal.esa.int/tiki-index.php?page=Open%20Software)

# EOxServer Technical Details

EOxServer implements the [OGC](http://www.opengeospatial.org/) Implementation Specifications EO-WCS and EO-WMS on top of [MapServer's](http://www.mapserver.org) [WCS](http://www.opengeospatial.org/standards/wcs) and [WMS](http://www.opengeospatial.org/standards/wms) implementations.

EOxServer is released under the [EOxServer Open License](http://eoxserver.org/doc/copyright.html) a MIT-style license and written in [Python](http://www.python.org/) and entirely based on Open Source software including [MapServer](http://www.mapserver.org), [Django](http://www.djangoproject.com/), [GDAL](http://www.gdal.org/), [SpatiaLite](http://www.gaia-gis.it/spatialite/), or [PostGIS](http://postgis.refractions.net/), and [PROJ.4](http://trac.osgeo.org/proj/). Versions 0.1.x are released under the GNU General Public License.

The currently available functionality includes:
* Support of GML AP – Coverages for RectifiedGridCoverages
* Support of adopted WCS 2.0 specification (Core including GetCapabilities, DescribeCoverage, and GetCoverage requests, KVP-, and XML/POST protocol binding)
* Anticipated support of envisaged extensions: Coverage format, GeoTIFF encoding, predefined (or EPSG) CRSs, scaling & interpolation, and non-referenced access. By "anticipating" we mean to reflect the latest WCS.SWG discussions as well as to follow the relevant parts of the previous 1.1 and 1.0 versions of WCS.
* Support of 2-D EO Coverages derived from gmlcov:RectifiedGridCoverage
* Support of 2-D EO Coverages derived from gmlcov:ReferenceableGridCoverage
* Support of Dataset Series as a collection of EO Coverages e.g. in a time series
* Support of new DescribeEOCoverageSet operation on Dataset Series and EO Coverages
* Support of Stitched Mosaic of Rectified EO Coverages including concept of contributingFootprint
* Support of EO Metadata (retrieval and evaluation in DescribeEOCoverageSet operation)
* Protocoll bindings supported:
   * KVP
   * XML/POST (used together with SOAP2POST Proxy to support XML/SOAP protocol binding)
* Coverage formats supported:
   * GeoTIFF
   * Formats supported by the GDAL library (support needs to be verified for each required format separately)
* Support of EO-WMS for EO Coverages

# EOxServer Wiki

This wiki is a major source of information and collaboration both for EOxServer users and developers. Please feel free to add any relevant information to the wiki.

Development discussions take place at the RfcDiscussions page and sub-pages. Feel free to add your comments.

## Testing
* [EOxServer autotest instance](http://eoxserver.org/doc/en/developers/autotest.html)
* [[OGC CITE Compliance|OgcCiteCompliance]]

## User Notes
* [EOxServer Users’ Guide](http://eoxserver.org/doc/en/users/index.html)
* [[EOxServer NEST Branch|EoxServerNest]]
* [[Videos featuring EOxServer|EoxServerVideos]]
* ...

## Developer Notes
* [EOxServer Developers’ Guide](http://eoxserver.org/doc/en/developers/index.html)
* [Trunk Documentation](http://eoxserver.org/doc_trunk/en/), [0.3 Branch Documentation](http://eoxserver.org/doc_0.3/en/), [0.2 Branch Documentation](http://eoxserver.org/doc_0.2/en/)
* [Trunk API Documentation](http://eoxserver.org/apidoc/), [0.3 Branch API Documentation](http://eoxserver.org/apidoc_0.3/), [0.2 Branch API Documentation](http://eoxserver.org/apidoc_0.2/)
* [[Developer Guidelines|DeveloperGuidlines]]
* [Jenkins Continuous Integration](http://jenkins.eox.at)
* [[MapServer Integration|MapServerIntegration]]
* [[ESA Summer of Code in Space (SOCIS) Ideas|SocisIdeas]]
* [[RFC Discussions|RfcDiscussions]]
* ...

<!--
Possible developer notes:
* [AddModules Extending EOxServer Functionality]
* [ServerClasses EOxServer Class Reference]
-->
