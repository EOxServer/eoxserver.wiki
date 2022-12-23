This is a non-exhaustive growing collection of general developer guidelines.

# Continuous Integration

We're using GitHub Actions for Continuous Integration of all release branches and master. Please make sure you don't break the builds.

# Committing to the EOxServer GIT repository and pushing to GitHub

* All changes committed to git shall be supplemented with an informative description of the changes at commit time.
* In addition, any commits which include a change in the DB schema, and therefore requiring a DB migration after an upgrade, shall clearly indicate such a change and include proper migrations.