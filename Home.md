# The most important function is linking the imsmanifest file to the scorm activity once the package has been imported in another instance.

We have two Moodle instances: a production one and a test instance. The packages are unziped, linked and tested in the test enviromment. Once it is OK, the filesystem repositories are synced and the package is exported. To make that work, we needed a way to restore the imsmanifest link in the production instance.
