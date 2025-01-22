# This is an experimental release. I recommend you use v2.1.1 until v2.2.1 is released

# Changelog

## 2.1.2 (January 19, 2025)

**Pre Release**

* **Updated**
  * File structure
    * Updated the file structure to modules (such as `artifactsmmo_wrapper.subclasses`) instead of all in one file
  * Caching
    * Updated caching to use SQLite instead of In-Memory cache that refreshes every launch.
      * The cache has a refresh period of 2 days