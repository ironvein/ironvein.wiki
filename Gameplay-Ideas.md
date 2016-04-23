# Gameplay Ideas

I've had many people ask me "What's the plan?" when it comes to IronVein. On this page I will attempt to describe to you a rough vision for how I see IronVein in approximately 4 months time.

## The World

I want the world you play in to be 100% procedurally generated. As well as the basics (procedurally generated heightmaps and resources) I also hope to implement some more complex features. Caves, rivers, trees, swamps, lakes, oceans, small villages / hamlets, region-specific resources, biomes with different varieties of plant species, wildlife (birds, small land mammals, insects, fish, etc.).

To achieve this, I'll probably be simulating some basic underlying natural mechanisms. It's no good to simply scatter scatter animals and trees about the world (although I did this a lot in IronVein's 48-hour predecessor, Imperial). Instead, I'll need to simulate (at run-time) things like rainfall, ground percolation, temperature, ground acidity, slope, altitude, etc. to model an environment. Based on these initial variables, the game can decide where to correctly place biomes and features to make a more coherent world that feels far more natural than the mix-and-match biomes that Minecraft generates.