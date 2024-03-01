```JavaScript
BlockCrafting.addMultiblockStructure(MultiblockStructureBuilder.create("Test")
    .pattern("ddd", "ggg")
    .pattern("ddd", "ggg")
    .pattern("dds", "gdg")
    .center("s", Blocks.STONE)
    .whereCond("d", b => b == Blocks.DIRT)
    .where("g", Blocks.GRASS_BLOCK)
    .craftingItem("minecraft:stick")
    .result("2x minecraft:diamond")
    .build());

BlockCrafting.addMultiblockStructure(MultiblockStructureFileBuilder.create("FileTest")
    .file("structures/filetest.nbt")
    .center(Blocks.OAK_LOG)
    .craftingItemCond(i => i == Items.STICK)
    .result("2x minecraft:diamond")
    .build());
```
In the structure defined in the first example, the first layer is:
``` 
ddd
ddd
dds
```
The second layer is:
```
ggg
ggg
gdg
```
The structure in the second example is defined in the file structures/filetest.nbt.
