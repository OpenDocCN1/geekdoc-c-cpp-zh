# 192 Chapter 29 Reading and Writing Files

```
```csharp
HighScore[] highScores = new HighScore[highScoresText.Length];

for (int index = 1; index < highScoresText.Length; index++)
{
    string[] tokens = highScoresText[index].Split(',');
    string name = tokens[0];
    int score = Convert.ToInt32(tokens[1]);
    highScores[index] = new HighScore { Name = name, Score = score };
}
return highScores;
}
```
```

The **Split** method is going to be our friend when we read stuff from a file. This breaks one string into smaller strings, splitting it where it runs into a particular character (the commas in this case).

The **Convert** class has lots of different methods to convert to different types, so pick the ones you need to convert the incoming strings into the types that you need.

# Text-Based Files

We can also work with text files without doing it all at once, giving us more control over the process.

# Writing the File

We'll start with the **File** class again, but this time, instead of writing out the entire file all at once, we'll just open the file for writing. In doing so, we'll end up with a **FileStream** object, which we'll wrap in a **TextWriter** object to simplify the process, and use that to write out stuff as needed.

```
```csharp
FileStream fileStream = File.OpenWrite("C:/Place/Full/Path/Here3.txt");
StreamWriter writer = new StreamWriter(fileStream);

writer.Write(3);
writer.Write("Hello");

writer.Close();
```
```

The **OpenWrite** method returns a **FileStream** object. We could use **FileStream** directly, but it is very low level, and requiring work with individual bytes. Since we don't want to spend our lives pushing bytes around, we wrap the **FileStream** object in a **StreamWriter** object, which works at a higher level. We can then ask it to directly write **strings**, **ints**, and other things with the **Write** method.

When we're done writing, we call the **Close** method to release any connections we have to the file.

# Reading the File

Reading a file this way is actually more troublesome than writing it was. The problem is that when we write stuff out to a file, there's no real way to know how it was structured. We lose our context when we write to a file this way. We could fall back to **File.ReadAllText** (and that's preferred in many cases). But it is worth showing how you could use **StreamReader** to mirror how we wrote our file out in the first place.

```
```csharp
FileStream fileStream = File.OpenRead("C:/Place/Full/Path/Here3.txt");
StreamReader reader = new StreamReader(fileStream);

char nextCharacter = (char)reader.Read();      // Read a single character at a time.
char[] bufferToPuffStuffIn = new char[2];       // Read multiple characters at a time.
reader.Read(bufferToPuffStuffIn, 0, 2);
string whatWasReadIn = new string(bufferToPuffStuffIn);

string restOfLine = reader.ReadLine();          // Read a full line at a time.
```
```