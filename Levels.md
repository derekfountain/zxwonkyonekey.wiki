Each level is held in a structure of type LEVEL_DATA, defined in levels.h. There's an array of these in levels.c. Most of the data for a levels is statically defined at compile time.

Each level entry contains a pointer to a function which will draw the level. This seemed like a good idea, allowing as it does the levels to be drawn by different pieces of code. In practise it turned out that I only use the SP1-based level drawing function, so this is another example of how doing something correctly looks very wasteful on the resource limited Spectrum.

The map layout data (i.e. the bit which describes the platforms and blocks) is a binary blob which implements a string printable by the well featured SP1 print function. See the [level designer][Level-Designer] page for more details on how this works.

Then there's a chunk of colour data, describing the colours of the background, the blocks, the jumpers, etc. I made a total pig's ear of this, if I'm honest. The level array data is used by the collision code to work out whether the player is on a solid block, a jump block, a collectable or whatever. But the code which draws them is embedded into the level map data by the level designer. Confusing and stupid; if I had to create any more levels I'd fix this. I'm not sure how though, it's a bit tangled between the C, the ASM and the level designer.

Then there's a bunch of other stuff regarding the tiles used to draw the blocks, where the doors and teleporters are, how many points and bonuses the level is worth, and so on. I really didn't try to optimise this for space. If I needed to reclaim some bytes, this would be a very useful area to start in.

