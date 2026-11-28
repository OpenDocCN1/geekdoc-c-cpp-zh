# # LEVEL 39
FILES

# ## Speedrun

+   - File-related types all live in the System. IO namespace.
+   - File lets you read and write files: `string[] lines = File.ReadAllLines( "file.txt" ); File.WriteAllText( "file.txt", "contents" );`
+   - File does manipulation (create, delete, move, files); Directory does the same with directories.
+   - Path helps you combine parts of a file path or extract interesting elements out of it. The File class is a vital part of any file I/O.
+   - You can also use streams to read and write files a little at a time.
+   - Many file formats have a library you can reuse, so you do not have to do a lot of parsing yourself.

Many programs benefit from saving information in a file and later retrieving it. For example, you might want to save settings for a program into a configuration file. Or maybe you want to save high scores to a file so that the player's previous scores remain when you close and reopen the game.

The Base Class Library contains several classes that make this easy. We will look at how to read and write data to a file in this level.

All of the classes we discuss in this level live in the System.IO namespace. This namespace is automatically included in modern C# projects, but if you're using older code, you will need to use fully qualified names or add a `using System.IO;` directive (Level 33).

# ## THE FILE CLASS

The File class is the key class for working with files. It allows us to get information about a file and read and write its contents. To illustrate how the File class works, let's look at a small Message in a Bottle program, which asks the user for a message to display the next time the program runs. That message is placed in a file. When the program starts, it shows the message from before, if it can find one.

We can start by getting the text from the user. This uses only things familiar to us: