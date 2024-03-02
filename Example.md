```JavaScript
BlockCrafting.addMultiblockStructure(MultiblockStructureBuilder.create("Test")
    .pattern("ddd", "ggg")
    .pattern("ddd", "ggg")
    .pattern("pds", "gdg")
    .center("s", Blocks.STONE)
    .whereCond("d", b => b == Blocks.DIRT)
    .where("g", Blocks.GRASS_BLOCK)
    .whereTag("p", "minecraft:planks")
    .craftingItem("minecraft:stick")
    .result("2x minecraft:diamond")
    .result(Item.of("minecraft:golden_sword").withNBT({ Unbreakable: 1 }))
    .build());
BlockCrafting.addMultiblockStructure(MultiblockStructureFileBuilder.create("FileTest")
    .file("structures/filetest.nbt")
    .center(Blocks.OAK_LOG)
    .craftingItemCond(i => i == Items.STICK)
    .result("100x minecraft:diamond")
    .build());
BlockCrafting.addMultiblockStructure(MultiblockStructureBuilder.create("Test2")
    .pattern("d", "s")
    .center("s", "minecraft:granite")
    .where("d", "minecraft:dirt")
    .craftingItemTag("forge:ingots")
    .result(Item.of("minecraft:acacia_boat", 2), "minecraft:stick")
    .build());
```
In the structure defined in the first example, the first (bottom) layer is:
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
