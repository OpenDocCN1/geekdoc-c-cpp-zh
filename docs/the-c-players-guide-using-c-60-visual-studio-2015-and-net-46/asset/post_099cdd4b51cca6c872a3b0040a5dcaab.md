
```
File.WriteAllText("highscores.csv", allHighScoresText);
}
```

To read the file back in and reassemble your high scores list, you may start off by reading in the entire text of the file, then *parse* (the process of breaking up a block of text into smaller, more meaningful components) the text and turn it back into our list of high scores.

The following code reads in the high score file we just created and turns it back into a high scores list:

```
public HighScore[] LoadHighScores(string fileName)
{
   string[] highScoresText = File.ReadAllLines(fileName);

   HighScore[] highScores = new HighScore[highScoresText.Length];
   for (int index = 0; index < highScoresText.Length; index++)
   {
      string[] tokens = highScoresText[index].Split(';');

      string name = tokens[0];
      int score = Convert.ToInt32(tokens[1]);

      highScores[index] = new HighScore { Name = name, Score = score };
   }

   return highScores;
}
```

You can see here that the **Split** method is going to be our good friend when we're reading in stuff from a file. This breaks one string into smaller strings, splitting it where it runs into a particular character (like the commas in this case).

The **Convert** class has lots of different methods to convert to different types, so pick the ones you need to convert the incoming strings into the types that you need.

## Text-Based Files

There's another way to handle text-based file I/O that is quite a bit more complicated, but allows us to do the writing or reading a little at a time instead of all at once.

### Writing the File

We'll start with the **File** class again, but this time, instead of writing out the entire file all at once, we'll just open the file for writing. In doing so, we'll end up with a **FileStream** object, which we'll wrap in a **TextWriter** object to simplify the process, and use that to write out stuff as needed.

```
FileStream fileStream = File.OpenWrite(@"C:\Place\Full\Path\Here3.txt");
StreamWriter writer = new StreamWriter(fileStream);

writer.Write(3);
writer.Write("Hello");

writer.Close();
```

The **OpenWrite** method returns a **FileStream** object. We can work with the **FileStream** object directly, but it is really low level. Like writing individual bytes. Since we don't want to spend our lives pushing bytes around, we wrap the FileStream object in a StreamWriter object, which works at a much higher level where we can ask it to write strings, ints, or other things with the Write method.

When we're done writing, we call the Close method to release any connections we have to the file.

### Reading the File

Reading a file this way is actually more troublesome than writing it was. The problem is that when we write stuff out to a file, there's no real way to know how it was structured to read stuff back in. So one approach is to fall back to the File.ReadAllLines method we saw before. You can mix and match, as you see fit. But it is still worth looking at how to read files in a way that mirrors how we wrote out these files.

Just keep in mind that this will be a bit more complicated, because we'll need to work at a bit lower level than we wrote our file out in. In most cases, going back to the earlier version will be the simplest.

```
FileStream fileStream = File.OpenRead("C:/Place/Full/Path/Here3.txt");
StreamReader reader = new StreamReader(fileStream);
```

```
// Read a single character at a time.
char nextCharacter = (char)reader.Read();
```

```
// Read multiple characters at a time.
char[] bufferToPutStuffIn = new char[2];
reader.Read(bufferToPutStuffIn, 0, 2);
string whatWasRead = new string(bufferToPutStuffIn);
```

```
// Read a full line at a time.
string restOfLine = reader.ReadLine();
reader.Close();
```

Like with writing, we start by opening the file, this time with the OpenRead method. We then wrap the FileStream object in a TextReader, and then we're ready to start reading.

To read in a single character, you can use the Read() method. It returns an int, so you'll need to cast it to a char.

You can also read in a whole bunch of text using a different overload of the Read method. You can see from the example above that to use this method you need to create an array of chars, and pass that in to the Read method. You also indicate which index to start writing in the array (we use 0 here) and how many characters to read in (2, in this case). This code also shows how you can easily convert the character array to a string.

The TextReader class has a few other methods that you may find valuable, so if you really want to go this route, take a look at what other methods it has.

When we're done, we call the Close method to make sure that we are no longer connected to the file.

## Binary Files

Binary files have a couple of advantages. First, binary files usually take up less space than text-based files. Second, the data is "encrypted" to some extent. (I'm using that term very loosely here, since this isn't true encryption.) Since it isn't text, people can't just open it and read it. It sort of protects your data.

### Writing the File

You'll see that this is very similar to the text-based version in the previous section. The code to write to a binary file is the same, with the exception of using a **BinaryWriter** instead of a **StreamWriter**:

```
```csharp
FileStream fileStream = File.OpenWrite("C:/Place/Full/Path/Here4.txt");
BinaryWriter writer = new BinaryWriter(fileStream);

writer.Write(3);
writer.Write("Hello");

writer.Close();
```
```

Like before, we open a **FileStream** that's connected to the file we want to work with **OpenWrite**. This time, though, we wrap it in a **BinaryWriter** instead of a **TextWriter**.

We can then call as many **Write** methods as we want. When we're done, we call **Close** to release our connection to the file.

### Reading the File

Reading a binary file is actually quite a bit simpler to work with than the text-based version was.

```
```csharp
FileStream fileStream = File.OpenRead("C:/Place/Full/Path/Here4.txt");
BinaryReader reader = new BinaryReader(fileStream);

int number = reader.ReadInt32();
string text = reader.ReadString();

reader.Close();
```
```

We open the file and wrap the **FileStream** object with a **BinaryReader**. Now, though, we can simply call the **BinaryReader**'s various versions of **Read**() — **ReadInt32** for ints, **ReadString** for strings, **ReadInt16** for short, and so on.

When we're done, we call **Close** to close our connection to the file.

## Error Handling and Exceptions

- **In a Nutshell**
- Exceptions are C#'s built-in error handling mechanism.
- Exceptions package up information about a problem in an object, and are "thrown" from the method that discovered the problem back up the call stack until it finds a place that can catch/handle the error, or until it reaches the top of the call stack and kills your program.
- If you know you are running code that could potentially cause a problem, you wrap it in a try-catch block, putting the type of exception in the parentheses of the catch block: try { /* exception thrown here? */ } catch(Exception e) { /* handle problem here */ }
- You can catch Exception or any type derived from Exception (e.g., FormatException). Catching a more specific type will catch only that type of error, leaving other types to other catch blocks.
- You can string together multiple catch blocks, going from most specific to least specific types of exceptions: try { catch(FormatException e) { /* handle format errors here */ } catch(Exception e) { /* handle all other errors here */ }
- You can create your own types of exceptions by deriving from the Exception class.
- If your code discovers a problem, you can start an exception with the throw keyword: throw new Exception("An error has occurred.");
- Exception filters allow you to catch an exception only if certain conditions are met, letting others go on to another catch clause: catch(Exception e) if(e.Message == "Message")

We've spent the entirety of this book so far pretending that everything in our program went according to plan. But the reality is, that's just not what happens. Sometimes a method is running, trying to do its job, when it discovers that something has gone terribly wrong.
