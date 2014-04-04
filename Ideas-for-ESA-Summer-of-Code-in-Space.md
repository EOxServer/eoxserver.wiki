This page is to collect ideas for the [ESA Summer of Code in Space (SOCIS)](http://sophia.estec.esa.int/socis/).

# 2014

* Asynchronous Processing: Currently EOxServer supports synchronous WPS processes, asynchronous processes for longer running tasks would be useful.
  * This could be achieved with [Celery](http://www.celeryproject.org/)
* Extending testing capabilities:
  * Investigating [nosetests](https://nose.readthedocs.org/en/latest/)
  * Additional unit/integration tests
  * Code test [coverage](https://pypi.python.org/pypi/coverage/3.7.1)
  * [pylint](http://www.pylint.org/)/[PEP8](https://www.python.org/dev/peps/pep-0008) conformance testing
  * [Travis-CI](https://travis-ci.org/) support
* Debian packages
* Evaluate removal of C extension module "reftools" and use other extension methods instead
  * Using a ctypes interface to directly access missing GDAL functionality
* Migration of documentation to [Read the Docs](https://readthedocs.org/)
* ...