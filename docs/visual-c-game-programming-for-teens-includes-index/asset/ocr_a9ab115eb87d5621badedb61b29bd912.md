# UPDATING THE LEVEL CLASS

We need to update the Level class to accommodate the more advanced features of the editor that have gone unused until now. The editor project is available in the chapter’s resource files with the full source code, but we already covered the editor in detail back in Chapter 6, “Creating the Dungeon Editor.” As you may recall, the content of a level file is plain XML data that can be viewed and edited in a text editor. Among the tile data fields are four generic data fields that store strings, so you can put any data you want there—whole numbers, decimal numbers, names, descriptions, etc. You could use one as a searchable item name field and then add an item to the game world at that tile location, or even something as exotic as a script function name. Here are the data fields for each tile already supported by the level editor:

+   - Tile palette number
+   - Data 1
+   - Data 2
+   - Data 3
+   - Data 4
+   - Collidable
+   - Portal
+   - Portal X
+   - Portal Y
+   - Portal file

These fields are sufficient for now, but we can add new ones to meet the design goals for a new game in the future if needed. We need to make a few new changes to the Level class (Level.cs) to handle all of the data fields from a level file. First, the new data fields need to be added to the tilemapStruct structure, and then we need to add a function to return tile data at a specified index in the tilemap so that the player’s character sprite can interact with the level. In other words, we need to find out where the portals are and let the character get teleported! Here is the new Level class with an expanded tilemapStruct and loadTilemap() function. The new items are highlighted in bold.