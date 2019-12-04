# EOxServer is a server for Earth Observation (EO) data

EOxServer's mission: *_To provide an Open Source software framework to ease the online provision of big Earth Observation data archives via Open Standard services for efficient exploitation by users._*

* Open Source:                         MIT-style license
* software framework:                  Entirely based on Open Source (Python, MapServer, Django, GDAL, etc.)
* ease online provision:               Admin GUI and command line data registration
* big Earth Observation data archives: Operators register existing raster data archives
* Open Standard services:              Open in the sense of freely available; Open Geospatial Consortium (OGC); OpenSearch, WMS, WCS, EO-WMS, EO-WCS
* efficient exploitation by users:     User defined sub-setting; view and download

Work on EOxServer has been partly funded by the [European Space Agency (ESA)](http://www.esa.int/esaMI/ESRIN_SITE/) in the frame of the [HMA-FO](http://wiki.services.eoportal.org/tiki-index.php?page=HMA-FO) and [O3S](http://wiki.services.eoportal.org/tiki-index.php?page=O3S) projects.
[![HMA Logo](https://raw.github.com/wiki/EOxServer/EOxServer/images/HMA_Logo.jpg)](http://rssportal.esa.int/tiki-index.php?page=Open%20Software)

# EOxServer Technical Details

EOxServer implements the [OGC](http://www.opengeospatial.org/) Implementation Specifications EO-WCS and EO-WMS on top of [MapServer's](http://www.mapserver.org) [WCS](http://www.opengeospatial.org/standards/wcs) and [WMS](http://www.opengeospatial.org/standards/wms) implementations.

EOxServer is released under the [EOxServer Open License](http://eoxserver.org/doc/copyright.html) a MIT-style license and written in [Python](http://www.python.org/) and entirely based on Open Source software including [MapServer](http://www.mapserver.org), [Django](http://www.djangoproject.com/), [GDAL](http://www.gdal.org/), [SpatiaLite](http://www.gaia-gis.it/spatialite/), or [PostGIS](http://postgis.refractions.net/), and [PROJ.4](http://trac.osgeo.org/proj/). Versions 0.1.x are released under the GNU General Public License.