
The ContainsIndex() method takes two arguments. The first argument is the name of the array, and the second argument is the index you're checking for. The method returns True or False depending on whether the index exists in the array. Note that the statement on line 5 returns False, because age isn't an indexed array.

Line 6 shows that searching for the index is case insensitive, which is why the search for the index homer returns True. Also, searching the score array for index 1 (as a string) or index 1 (as a number), both returned True.

If you're not sure whether an array includes a particular index, you can use the ContainsIndex() method to find out. This method is especially helpful if you're working with very long arrays.

## Does It Have a Particular Value?

The Array object also offers a method that checks whether an array contains a certain value. Run the program in Listing 16-7 to discover how the ContainsValue() method works:

```
1 ' ContainsValue.sb
2 age["Homer"] = 18
3 age["Marge"] = 17
4 score[1] = 90
5 ans1 = Array.ContainsValue(age, 18) ' Returns True
6 ans2 = Array.ContainsValue(age, 20) ' Returns False
7 ans3 = Array.ContainsValue(score, 90) ' Returns True
8 TextWindow.WriteLine(ans1 + ", " + ans2 + ", " + ans3)
```

Listing 16-7: Demonstrating the ContainsValue() method

The ContainsValue() method returns True or False depending on whether the value it checks for exists in the array.

NOTE Unlike the ContainsIndex() method, the ContainsValue() method is case sensitive. So it's best to be consistent with your casing!

## Give Me All the Indices

Another useful method of the Array object is GetAllIndices(). This method returns an array that has all the indices of a given array. The first element of the returned array has an index of 1. To understand how this method works, run the program in Listing 16-8:

```
1 ' GetAllIndices.sb
2 age["Homer"] = 18
3 age["Marge"] = 17
4 names = Array.GetAllIndices(age)
5 TextWindow.WriteLine("Indices of the age array:")
6 For N = 1 To Array.GetItemCount(names)
7 TextWindow.WriteLine("Index" + N + " = " + names[N])
8 EndFor
```

## Listing 16-8: Demonstrating the GetAllIndices() method

Line 4 calls GetAllIndices() to find all the indices of the age array. This method returns an array, which it saves in the names identifier. The code then starts a loop that runs from the first to the last element in names. Note how the code uses the GetItemCount() method to figure out this value. Here's the output of this code:

```
Indices of the age array:
Index1 = Homer
Index2 = Marge
```

Now let's put the methods you've learned to good use. Do you think your computer is intelligent enough to write poems? Well, let's see!

## TRY IT OUT 16-3

Open the file AnimalSpeed.sb from this chapter's folder. This game quizzes the player on the top speed (in miles per hour) of different animals. The program has an associative array that looks like this:

```
speed["cheetah"] = 70
speed["antelope"] = 60
speed["lion"] = 50
... and so on
```

Run this game to see how it works. Which Array object methods does the game use? Explain how the game works, and then come up with some ideas to make the game more fun. Make sure you do all of this assignment. Don't be a cheetah!

## Your Computer the Poet

Now let's use what we've learned about associative arrays to write a program that generates poems. This artificial poet selects words randomly from five lists (article, adjective, noun, verb, and preposition) and combines them into a fixed pattern. To give the poems a central theme, all the words in these lists are related to love and nature. Of course, we might still end up with some silly poetry, but that's just as fun!

> The idea of this program is adapted from Daniel Watt's Learning with Logo (McGraw-Hill, 1985).

Figure 16-1 shows the user interface for the application.

![](img/4f18c322037ed1f8f46837dd6e5e99d0_249_0.png)

Figure 16-1: The user interface for the Poet.sb application

Every time you click the **New** button, the poet recites a new poem. Each poem includes three lines that follow these patterns:

- **Line 1:** article, adjective, noun
- **Line 2:** article, noun, verb, preposition, article, adjective, noun
- **Line 3:** adjective, adjective, noun

The following sections guide you through the creation of this program.

## Step 1: Open the Startup File

Open the file *Poet_Incomplete.sb* from this chapter's folder. The file contains one subroutine named *CreateLists()*, which creates the five lists you'll need in this program. This subroutine was added to save you from having to type a whole bunch of words. This is what it looks like:

```
Sub CreateLists
    article = "1=a;2=the;...;5=every"
    adjective = "1=beautiful;2=blue;...;72=young"
    noun = "1=baby;2=bird;...;100=winter"
    verb = "1=admires;2=amuses;...;92=whispers"
    preps = "1=about;2=above;...;37=without"
End Sub
```

The ellipses (...) take the place of the missing array elements, but you can see all these elements when you open the file.

## Step 2: Set Up the Graphical User Interface

Add the code in Listing 16-9 to the beginning of the program file to set up the graphical user interface (GUI) and register the button’s event handler.

```
1 GraphicsWindow.Title = "The Poet"
2 GraphicsWindow.CanResize = "False"
3 GraphicsWindow.Width = 480
4 GraphicsWindow.Height = 360
5 GraphicsWindow.FontBold = "False"
6 GraphicsWindow.FontItalic = "True"
7 GraphicsWindow.FontSize = 16
8
9 path = Program.Directory
10 GraphicsWindow.DrawImage(path + "\\Background.png", 0, 0)
11 Controls.AddButton("New", 10, 10)
12
13 CreateElements()
14
15 artCount = Array.GetItemCount(article)
16 adjCount = Array.GetItemCount(adjective)
17 nounCount = Array.GetItemCount(noun)
18 verbCount = Array.GetItemCount(verb)
19 prepCount = Array.GetItemCount(prep)
20
21 Controls.ButtonClicked = OnButtonClicked
22 OnButtonClicked()
```

## Listing 16-9: Setting up the GUI

The program starts by initializing the graphics window (lines 1–7), drawing the background image (lines 9–10), and creating the New button (line 11). Next, it calls the CreateElements() subroutine to initialize the five indexed arrays (line 13). Then the program uses the Array object to get the number of items in each array and saves these values in lines 15–19. This way, you can append more elements to the end of these arrays without affecting the rest of the program. For example, if you wanted to add a 73rd adjective, you could add 73=callipygous; within the quotes at the end of the adjectives array line in the CreateElements() subroutine. Because line 16 in Listing 16-9 gets the count of the elements in that array, the new elements you add are automatically counted and randomly selected for the poem, just like the other elements.

Finally, the program registers a handler for the ButtonClicked event (line 21) and calls the handler subroutine to display the first poem (line 22).

## Step 3: Respond to Button Clicks

Now you need to add the OnButtonClicked() subroutine, which is shown in Listing 16-10.

```
1 Sub OnButtonClicked
2 GraphicsWindow.DrawImage(path + "\\Background.png", 0, 0)
3
4 MakeLine1() ' Constructs poemLine1
5 MakeLine2() ' Constructs poemLine2
6 MakeLine3() ' Constructs poemLine3
7
8 GraphicsWindow.DrawText(180, 140, poemLine1)
9 GraphicsWindow.DrawText(100, 165, poemLine2)
10 GraphicsWindow.DrawText(180, 190, poemLine3)
11 EndSub
```

## Listing 16-10: The OnButtonClicked() subroutine

This subroutine redraws the background image to clear the graphics window (line 2). It then calls the three subroutines that author the three lines of the poem (lines 4–6) and draws these lines in the graphics window (lines 8–10). Next, you'll add the three missing subroutines.

## Step 4: Write the Poem's First Line

The poem's first line is written in this form: article, adjective, noun. Add the subroutine in Listing 16-11, which creates the poem's first line and assigns it to the poemLine1 variable:

```
1 Sub MakeLine1
2   art1 = article[Math.GetRandomNumber(artCount)]
3   adj1 = adjective[Math.GetRandomNumber(adjCount)]
4   noun1 = noun[Math.GetRandomNumber(nounCount)]
5   poemLine1 = art1 + " " + adj1 + " " + noun1
6 EndSub
```

## Listing 16-11: The MakeLine1() subroutine

The MakeLine1() subroutine selects three random words from the article, adjective, and noun arrays and stores the values in art1, adj1, and noun (lines 2–4). It then fills poemLine1 by appending these variables with a whitespace in between them (line 5).

## Step 5: Write the Poem's Second and Third Lines

The MakeLine2() and MakeLine3() subroutines are very similar to MakeLine1(). The second line takes this form: article, noun, verb, preposition, article, adjective, noun. The third line takes this form: adjective, adjective, noun, verb. Create these subroutines on your own. If you get stuck, open the file Poet.sb to see how we wrote these subroutines. When you're done, recite your favorite poem output to your family or friends, and see if they think you wrote it!

The Array object includes three more methods that create a different type of array: SetValue(), GetValue(), and RemoveValue(). Although these methods work well, the bracketed style of array is more universal among programming languages and is the reason this book focuses on that style. To learn more about these three methods, check out the online resources and review guide for this chapter at https://www.nostarch.com/smallbasic/.
