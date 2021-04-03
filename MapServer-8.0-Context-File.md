**Author:** Steve Lime<br>
**Contact:** steve.lime@state.mn.us<br>
**Status:** In progress<br>
**Last update:** 2021-03-31<br>
**Version:** MapServer 8.0<br>

## Overview

Securing the MapServer CGI application requires setting environment variables at the web server level. While not particularly difficult it does require access to web server configuration files and the approach can vary greatly from platform to platform. In addition there are opportunities to improve overall MapServer security at the mapfile level by allowing a site administrator to set restrictions at a site level. For example:

* a registry of plugins can be defined centrally to limit what can be specified within a mapfile
* all mapfiles could be defined as immutable - so no runtime changes would be allowed site-wide
* validation patterns for common attributes - for consistency

While much of this could be done via environment variables it becomes cumbersome and error prone.

## Proposed Approach

We propose introducing a mapserver context file (basically an ini file) that is loaded by the MapServer CGI at runtime and provides site-level configuration apart from what is done with a mapfile. 

### Identifying the Context File

At present, a single environment variable (MS_CONTEXT_FILE) is referenced to determine what context file to load. While it's somewhat ironic to propose using an environment variable to specify a configuration file that avoids setting environment variables - in this instance the approach allows different deployments on the same server to operate under different contexts. It should be possible to set the context via other mechanisms (e.g. at compile time) but that needs to be further investigated.

### Processing the Context File

The context file would look similar to a mapfile with familiar SECTION ... END constructs. In fact, we can use the existing lexer to process the file without incurring the overhead of adding another parser or dependencies on other libraries. The contextObj stucture is basically just a series of hashes (hashObj) used to group similar configuration elements. Currently it consists of:

* ENV: references to the various environment variables currently supports (e.g. MS_MAP_NO_PATH)
* MAPS: a curated list of mapfiles available identified by a key. If MS_MAP_NO_PATH is set then **only** those keys can be used with the CGI map parameter. This is currently supported via environment variables.
* PLUGINS: a curated list of plugins list of plugins identified by a key. This is new functionality.

Other sections could include METADATA and VALIDATION - places general purpose configuration information is held.

### Relationship to the Mapfile

The current proof of concept implementation requires the context file. Upon successful loading of both the context and the map files the contextObj is added to the mapObj as a read-only member so that it can be referenced as necessary. Destroying the mapObj does not destroy the contextObj, that is done separately.

One challenge is that not all bits of MapServer code that reference environment variables (e.g. msFontCacheSetup() in fontcache.c) have access to the mapObj. One easy solution would be to push all key/value pairs defined in the ENV section into the environment using putenv() so that no changes would be needed elsewhere.

### File Definition

```
#
# Example Context File
#
CONTEXT
  ENV
    # Available variables (https://mapserver.org/environment_variables.html):
    #   MS_MAP_PATTERN - regex used to validate map variable values
    #   MS_MAPFILE - default mapfile if no value is passed in the map variable
    #   MS_MAP_NO_PATH - limits access to a curated set of maps (by key)
    MS_MAP_NO_PATH "true"
  END
  MAPS
    MAP1 "/opt/mapserver/myapp/map1.map"
    MAP2 "/opt/mapserver/myapp/map2.map"
  END
END
```

### MapScript Support

This is primarily a resource to support the configuration of the MapServer CGI application. However...

### New Source Files

* _mapserver-context.cpp/mapserver-context.h_: core implementation, defines loading function and helper functions (e.g. msContextGetEnv()) that preserve backward-compatibility (check environment and then context).

### Source Files Changed

* _mapserv.c_: load context file, abort if not found.
* _mapserver.h_: add context member to mapObj struct.
* _mapfile.c_: initialize context member of mapObj struct to NULL.
* _mapservutil.c_: msCGILoadMap() uses msContextGetEnv() instead of getenv(); adds contextObj reference to mapObj.

### Build Files Changed

* _CMakeLists.txt_: typical integration of new source files.

## Limitations/Caveats
TBD

## Backwards Compatibility Issues

This depends largely on whether a context file is required or not. If required then this obvious represents a departure from previous versions of MapServer. This will need to be the case if we really want to improve configuration separation for certain parts of the mapfile, for example plugins. 

The regression test suite would need its own context file added.

## Security Implementations

The intention is to improve overall security and ease of configuration. Context files would need to stored in trusted locations with access limited to appropriate individuals.

## Performance Implications

The context file will have to be read and processed incurring a bit of overhead. Although given the I/O associated with a typical MapServer request we would expect the impact to be relatively small.  

## Ticket ID and References

* [POC Branch](https://github.com/sdlime/mapserver/tree/context)
