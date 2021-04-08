**Author:** Steve Lime<br>
**Contact:** steve.lime@state.mn.us<br>
**Status:** In progress<br>
**Last update:** 2021-04-06<br>
**Version:** MapServer 8.0<br>

## Overview

MapServer RFC-56 put controls in place to limit access to mapfiles using environment variables (MS_MAP_NO_PATH and MS_MAP_PATTERN) set at the web server level. Since they are optional it puts the burden on users and binary distribution owners to set them. This is a simple proposal to **require** that configuration. The MapServer CGI simply won't run otherwise.

## Proposed Approach

I propose two changes to the msCGILoadMap() function:

1. Require that either MS_MAP_NO_PATH or MS_MAP_PATTERN is set.
2. Adding a regex that blocks problematic character sequences (e.g. ..) by default. This makes writing MS_MAP_PATTERN values easier and less error prone. The regex could be overridden if necessary by power users.

## Backwards Compatibility Issues 

This is a breaking change for installs that are not limiting mapfile access - a good thing IMHO. Sites that are using the environment variables would likely not notice. The patch could easily be applied to existing branches.

The regression test suite will break with this change, how to handle?

1. Could require setting a value for MS_MAP_PATTERN.
2. As Even pointed out, perhaps there is a way to differentiate between CGI and command-line execution. In CGI environment, https://tools.ietf.org/html/rfc3875 requires that SERVER_NAME is set.

## Security Implementations

None anticipated. The intention is to improve security posture by default and ease of configuration. 

## Performance Implications

None. 

## Ticket ID and References

https://github.com/MapServer/MapServer/pull/6284