Currently, map import/export is done via JSON.

I'm not the biggest fan of this, because it's a really verbose way of doing things. From a dev POV though it's a quick-n-easy approach that will do for now.

A long-term solution I think should involved a custom syntax that we write to/from. Maybe...
 - layerName=height,width,[long string of symbols representing each tile, and objects on those tiles]
 - each terrain or object could be a code (like Gnd, Ice, Rck, Pl1, Gol), with any additional configuration supplied in brackets (like Pl1(dir=up), Ldr(id=A,to=B),...)

Import/Export could interact with validation, but doesn't need to any time soon.