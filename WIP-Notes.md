* every actor placed in the world MUST use the same plugin (if not using script); otherwise there will likely gazebo errors like `Error in 'gzserver': malloc(): memory corruption: xyz` occur

`<plugin name="actor1" filename="libactor_plugin_social.so">`

`...`

`<plugin name="actorN" filename="libactor_plugin_social.so">`

***


* https://bitbucket.org/osrf/gazebo/commits/3794eac

***

If Eclipse doesn't recognize ignition library then add the following external include paths:

`/usr/include/ignition/math3`

`/usr/include/ignition/transport3`

`/usr/include/ignition/msgs0`

And as an include directive use this:

`#include <ignition/math.hh>`

Then in Eclipse run the following:

`Index->Rebuild `

and optionally 

`Index->Freshen All Files`