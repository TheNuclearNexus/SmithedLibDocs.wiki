Placement works by detecting when a block entity is placed containing a specific item. The full list of supported block entities can be found [here](https://github.com/TheNuclearNexus/SmithedCore/blob/master/datapack/data/smithed/tags/blocks/core/placeable.json).
# Setup
## The item
1) Pick your block entity of choice
2) Give it the proper nbt, replacing ``example:test`` with your block’s id
```
{BlockEntityTag:{Items:[{id:\"minecraft:stone\",Count:1b,Slot:0b,tag:{smithed:{block:{id:\"example:block\"}}}}]}}
```
## Handle the placement
1) Create a main ``handler`` function
```mcfunction
@tag smithed:core/place_block
```