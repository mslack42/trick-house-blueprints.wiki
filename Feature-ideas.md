MVP kinda exists now. So the following is a list of ideas that may or may not be implemented in the framework I've got. Ideally, some effort will be put into striking items through once they are implemented.
Think of this as the backlog of my backlog - don't want loads of tickets on my project board just to intimidate myself!

General
* Embed a 'preview mode' into the designer
* Only allow export on a level that has been solved by its designer (something-something secret environment variable and checksums?)
* Organise puzzles by collection
* Keep track (locally) of which puzzles are solved, and display this
* Capture level success based on elements within it
* Improve terrain display - e.g. fuzzy border between ice and ground, curved rock edges when bordering non-rock
* Simplify 'game engine' by attaching traits to objects and terrain (e.g. left-passable, top-passable, ..., blocks-movement, ...)
* reset button
* undo button
* styling of designer
* touch controls for mobile gameplay
* Accessibility (via shadcn) and form improvements
* Validation etc.
* Mobile support
* styling around the tiles and graphics of the game (engine)

Specifically puzzle features
 * ladders for multiple floors (what should be done to support partial reset for a specific floor to prevent losing states)
 * slush terrain - ice terrain of slide-distance only 1 (implement via multiple states - Stopped -> Slush-Slide -> Slush-Slow -> Stopped)
 * stairs and bridges - purely scenery
 * jump ledges - one-way obstacles
 * keys and doors
 * collapsible walls and rocks
 * weight buttons and doors
 * push blocks as obstacles
 * delivery blocks are level goal
 * teleport tiles
 * arrows that spin-push (and stopping tiles)
 * see-saw
 * rotating doors (a la gen 3 wind obstacle)
 * same playable character (and you can toggle between all clones)
 * different playable characters (that you can toggle between)
 * crackable ice
 * holes that fall through to lower floors
 * push blocks that just keep rolling
 * invisible walls
 * merry-go-rounds
 * a way of changing e.g. arrow push tiles
 * fragile floor
 * magnets
 * rails and carts