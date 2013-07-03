# OGC CITE Compliance

Download [teamengine2.0](http://sourceforge.net/projects/teamengine/) binary zip-archive.

Extract the file-system. Allow execution for all scripts in 'bin' directory. E.g: on a Linux box:

    chmod +x path/to/teamengine2.0/bin/*

Checkout the latest trunk of the [WCS 2.0.0 test scripts](https://svn.opengeospatial.org/ogc-projects/cite/scripts/wcs/2.0.0/trunk/)

To start the tests:

    path/to/teamengine2.0/bin/test.sh -source=path/to/trunk/ctl/wcs2suite.xml -source=path/to/trunk/ctl/get-kvp.xml
