```
   File.WriteAllAllText("highscores.csv", allHighScoresText);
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

      highScores[index] =new HighScore( { Name = name, Score = score });
   }

   return highScores;
}
```

You can see here that the **Split** method is going to be our good friend when we're reading in stuff from a file. This breaks one string into smaller strings, splitting it where it runs into a particular character (like the commas in this case).

The **Convert** class has lots of different methods to convert to different types, so pick the ones you need to convert the incoming strings into the types that you need.

# ## Text-Based Files

There's another way to handle text-based file I/O that is quite a bit more complicated, but allows us to do the writing or reading a little at a time instead of all at once.

# ### Writing the File

We'll start with the **File** class again, but this time, instead of writing out the entire file all at once, we'll just open the file for writing. In doing so, we'll end up with a **FileStream** object, which we'll wrap in a **TextWriter** object to simplify the process, and use that to write out stuff as needed.

```
FileStream fileStream = File.OpenWrite(@"C:\Place\Full\Path\Here3.txt");
StreamWriter writer = new StreamWriter(fileStream);

writer.Write(3);
writer.Write("Hello");

writer.Close();
```

The **OpenWrite** method returns a **FileStream** object. We can work with the **FileStream** object directly, but it is really low level. Like writing individual bytes. Since we don't want to spend our lives