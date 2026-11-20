```
art = File.ReadContents("article.txt")
```

![](bbox=[0.24, 0.12, 0.84, 0.28])

Figure 19-6: Reading the contents of the article.txt file into an array named art

Look at this statement:

```
art = File.ReadContents("article.txt")
```

We automatically load the contents of the article.txt file into an array named art that contains the five elements shown in Figure 19-6.

Open the file Poem_Incomplete.sb in the Chapter 19 folder. The folder contains the background image and the five input files we’ll need. The file also contains an empty placeholder for the CreateLists() subroutine, which you’ll add now. This subroutine is shown in Listing 19-9.

```
Sub CreateLists
    article = File.ReadContents(path + "\article.txt")
    adjective = File.ReadContents(path + "\adjective.txt")
    noun = File.ReadContents(path + "\noun.txt")
    verb = File.ReadContents(path + "\verb.txt")
    prepos = File.ReadContents(path + "\preposition.txt")
EndSub
```

Listing 19-9: The CreateLists() subroutine

Run this program. It should work the same way as before but with an advantage! A user can now change the input files to create her own custom poems.

# Math Wizard

In this example, we’ll create a program featuring a wizard who seems to know a lot about math. The wizard isn’t Merlin, Gandalf, or Harry Potter: welcome to the world of the Math Wizard! The wizard starts by asking the user to think of a secret number. He then requests the user perform some mathematical operations on that number (such as doubling the number, subtracting two, dividing the answer by 10, and so on). At the end, the