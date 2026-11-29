![](bbox=[0.108, 0.092, 0.832, 0.562])

Figure 10.1
The character editor tool.

# LOADING CHARACTER FILES

You know what type of data you want to use in the game based on the descriptions of the various classes discussed so far, and that data is now editable with the new character editor tool. How, then, do you make use of these character files in the game? We already have a very convenient Level class that makes the game world scroll very easily with code like this:

```
Level level = new Level(game, 25, 19, 32);
level.loadTilemap("sample.level");
level.loadPalette("palette.png", 5);
```

After loading the level, we can scroll and draw the level with simple properties based entirely on the data inside the .level file! I want the same kind of