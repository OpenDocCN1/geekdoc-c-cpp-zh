Run the program again, but this time enter Pizza rules! Did it work this time? Yep! The reason is that when you compare strings, they must be an exact match. All the capitalization, spacing, and punctuation must match. Note that the other relational operators (<, <>, >, and >=) can’t be used with strings. If you use any of these operators with non-numeric strings, the result will always be false.

# The If/Else Statement

Your mom calls you back again and gives you more instructions. “One more thing! If Captain Snarf’s is closed, please stop by LongLine Grocery and get a frozen pizza.” Now you can use If/Else statements in Small Basic to help you!

The If/Else statement (also called the two-way If statement) lets you take one action when the condition’s true and another action when the condition’s false. Figure 8-2 illustrates the structure of this statement.

If the condition is true, Small Basic runs the statements in the If block (between the If and Else keywords). If the statement is false, Small Basic runs the Else block (between the Else and EndIf keywords). So Small Basic runs the statements in only one of the two blocks (either the If block or the Else block).

You can write your mom’s new instructions as shown in Listing 8-3:

![](bbox=[0.58, 0.24, 0.9, 0.42])

Figure 8-2: The structure and flowchart of the If/Else statement

```
1 'SnarfPizza2.sb
2 TextWindow.WriteLine("Is Snarf's Pizza open?")
3 TextWindow.WriteLine("Enter 1 (for open) or 2 (for closed): ")
4 status = TextWindow.ReadNumber()
5
6 If (status = 1) Then
7   TextWindow.WriteLine("You bought a delicious pizzal")
8 Else
9   TextWindow.WriteLine("You got a frozen pizzal")
10 EndIf
11 TextWindow.WriteLine("Time to go home!")
```

Listing 8-3: Demonstrating the If/Else statement

If status = 1, meaning that Captain Snarf’s is open, you’ll buy a delicious pizza and go home. But if status is not 1 (Captain Snarf’s is not open), you’ll buy a frozen pizza from LongLine Grocery and go home.