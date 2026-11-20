totalSteps value. An integer value is used to keep track of the position since floating point values can begin to multiply small rounding errors over time.

```
void Update()
{
    if (UpdateTreadmill != null)
    {
        UpdateTreadmill();
    }
}
```

The last thing to do to update the segments is call the UpdateTreadmill() delegate in the Update() function of the ClassConstructors class. There are only points in code in contact with the TreadmillSegment. The only contact with the TreadmillSegment is made through the constructor.

# 7.10.2 When to Create a New Class

Now that we've been working with classes for a few chapters, you might begin to wonder how often you'll need to write a new class. It's a good idea to separate groups of related functions into separate class. The pattern in which the treadmill appears should be something we can have more control over. Comment out the use of the first Treadmill system and uncomment the UseTreadmillManager() function.

```
void Start()
{
    //UseTreadmillSegments();
    UseTreadmillManger();
}
```

This deactivates the first test of the treadmill setup to allow us to inspect how a file can be used to store the pattern of our treadmill. We start at the beginning of the TreadmillManager class.

```
public readonly static string ProjectPath = System.IO.Directory.GetCurrentDirectory();
```

A readonly static string with the ProjectPath ensures that we cannot change this value once the game has started. The static keyword here also allows us to access the value more globally.

```
public static void WritePatternExample()
{
    string filePath = ProjectPath + "\\pattern.txt";
    // filePath = C:\Users\<user name>\Documents\BookContents\Chapters\Chapter7\pattern.txt
    StreamWriter writer = new StreamWriter(filePath);
    string defaultPattern =
        "Treadmill left\n" +
        "Treadmill Center\n" +
        "Treadmill Right\n" +
        "Treadmill Right\n" +
        "Treadmill Center\n" +
        "Treadmill Left";
    // easier to read than a really long string.
    writer.Write(defaultPattern);
    writer.Close();
}
```