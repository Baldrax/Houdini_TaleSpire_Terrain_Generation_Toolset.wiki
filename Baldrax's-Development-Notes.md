## Intro
Hi, I'm the developer of this toolset. I have been in the Visual Effects industry for about 30 years and have been playing Dungeons and Dragons since I was about 11. I really like the look of TaleSpire but after a few projects utilizing Terrain I decided that there has to be a better way. Others had paved the way to creating the code to import/export TaleSpire slab codes, so I decided to try to use Houdini's terrain generation tools to make terrains for TaleSpire and that is how this project was born.

I do this in my spare time as a Hobby so the development is mainly based on my interests and needs. I do my best to make these tools accessible to others.
I'm often asked if I will ever make a stand-alone version of the tools, but that is outside the scope of this project as it heavily relies on Houdini to do the heavy lifting, but I do have thoughts on that (see below).

## Current Development

### Water Tile Support
With the addition of water tiles this opens up the ability to make pools and streams that are not all at one level and also creates some challenges. The system currently only creates a "shell" of terrain tiles, we now have to have ground tiles as well as a water level and fill in the difference of those with a volume of water tiles.
- [x] Make an option to turn off random rotation of tiles, the water tiles don't look nice if they aren't all facing the same direction.
- [x] Develop a way to represent the varying water level that is easy to use.
- [x] Create a secondary tile generation step to process the water areas.
- [x] Add tiles underneath the water surface down to the ground.
- [ ] Add an option when scattering to limit the height of scattered object to the water level. This would be for things submerged in the water that you
do not want poking out of the surface, like seaweed, or swimming fish.

### TaleSpire Copy Node (working title)
I want to create a node that allows precise placement of Props to compliment the TaleSpire_Scatter node.
This would allow the creation of things like fences, rows of crops/trees, cobblestones for roads. Anything you don't just want placed at random.
- [x] Import points and place an "Object Set" on them.
- [x] Allow user defined rotation along with random.
- [ ] Allow exporting a slab directly from the node.

### TaleSpire Object Enhancements
The existing TaleSpire Object node could do for some extra features and further integration with other nodes in the system.
- [x] Allow exporting a slab directly from the node. Why? You could potentially use this to import a slab consisting of props, rotate it to any angle (limited by 15 degree increments) then export it right back out.
- [x] Support tiles downstream, the system will currently send tiles through but they are not handled correctly. Objects with tiles will have to be limited to 90 degree rotations.
- [ ] Create a way to hand place TS Objects in a terrain project.

### Tiler Enhancements
- [x] Make an option for certain masks and biomes to split up tile generation. Currently all the tiles in the entire terrain are processed from 1x1 tiles to 2x2 tiles without any regards to biome boundaries or other potential features.
- [ ] Support other sizes of tiles, 1x2.
- [ ] Support layers of tiles, for overlapping 2 tilesets over each other for certain effects. (This can be done, but solution is not ideal)
- [x] Support props in tiles.
- [ ] Support tiles made entirely of props. I'm not sure how this would work yet.

### Other Items
- [ ] Add clustering/piling of props, like piles of leaves and mounds of dirt.
- [ ] Add prop debris, like leaves dropped around a tree.
- [ ] Prop/Tile Cleanup. Automatic removal of props or tiles that would not be visible.
- [ ] Biome Import/Export system or file format.

## Long Term Goals
Some of these are closer than others to being worked on, but rely on some of the current development to be finished first.
- Roads
- More complex terrain, overhangs, caves, arches
- Procedural building placement for cities and towns
- Farms
- Dungeons
- Houdini Shelf Tools for a better user experience.

## Ponderings of a Stand-Alone tool.
If I were to create a stand-alone version of this tool it would have to be a web-based submission and would likely need to be monetized in some way. It would still rely on Houdini running on a server as a service so there would be server fees and software licensing costs.
It would not be as fully featured as running the tools in Houdini locally, anything advanced UI-wise would likely not be worth the time investment as TaleSpire may add their own tools for this sort of thing or another VTT will come along that does all of this.

### Interface
The interface could be as simple as setting a map size and uploading Heightmaps and hand painted masks to depict biomes and masks for scattering features.
There could be a form to set custom assets and scattering rules and which masks those are applied to.
The projects would have to be saved so this would require a website that allows users to log in, create projects and store data.

### Processing
The form would then be submitted to the server/servers running Houdini and put in a queue to be processed. Each submission could take several minutes to complete so the results would have to be sent back to the main site or as an email to the user.