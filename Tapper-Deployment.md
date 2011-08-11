We just published “Tapper-Deployment” to github.

Tapper-Deployment should be useful for you once you got Tapper installed
with the Starterkit.

It is meant as a drop-in replacement for Tapper-Starterkit and

 - handles more complex deployment issues, 
 - has better upgrade behaviour, 
 - can install from github
 - takes care of 64/32 bit support, 
 - can install Python dependencies, 
 - etc., etc.

We try to keep the Starterkit as stable as possible and continue on
Tapper-Deployment.

Currently it also contains some OSRC specific parts (which produce
harmless error output) but we also happily accept patches to make it 
better working for you, too.


See the [README](https://github.com/amd/Tapper-Deployment/blob/master/README)
and some [comments on github](https://github.com/amd/Tapper-Starterkit/pull/1#issuecomment-1315790)
for more information.
