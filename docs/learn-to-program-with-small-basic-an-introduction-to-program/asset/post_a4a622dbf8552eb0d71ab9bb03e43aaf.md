
You can also use any method that returns a value inside the If condition. For example, if you create a pizza delivery video game and want to give the player an extra life when their score gets to 100, 200, 300, and so on, you can enter this:

```
If (Math.Remainder(score, 100) = 0) Then
```

This condition checks the remainder of the current score, score, divided by 100. If the remainder is 0, the If condition’s true and the player gets the extra life they earned.

## TRY IT OUT 8-2

Translate each of the following statements into a logical expression, and then check whether the condition’s true or false. Assume x = 4 and y = 5.

- 1. The sum of x and 3 is less than 8.
- 2. The remainder of x divided by 3 is 2.
- 3. The sum of x^2 and y^2 is greater than or equal to 40.
- 4. x is evenly divisible by 2.
- 5. The minimum of x and y is less than or equal to 10.

## Comparing Strings

We just showed you how to use relational operators to compare numbers, but in some applications you’ll need to compare strings. For example, you might need to check if a user entered the correct password for your program or if they guessed the right word in a word-guessing game.

You can use the = (equal) or <> (not equal) operators to test whether two strings are identical. Listing 8-2 asks the user to guess the secret passcode:

```
' SecretCode.sb
TextWindow.Write("Guess the secret code! ")
guess = TextWindow.Read()
If guess = "Pizza rules!" Then
    TextWindow.WriteLine("You're right!")
EndIf
TextWindow.WriteLine("Goodbye!")
```

## Listing 8-2: Comparing strings in Small Basic

Run this program several times, and try a few different guesses. For example, try entering pizza rules! (using a lowercase p). What happens?

Run the program again, but this time enter Pizza rules! Did it work this time? Yep! The reason is that when you compare strings, they must be an exact match. All the capitalization, spacing, and punctuation must match. Note that the other relational operators (<, <>, >, and >=) can’t be used with strings. If you use any of these operators with non-numeric strings, the result will always be false.

## The If/Else Statement

Your mom calls you back again and gives you more instructions. “One more thing! If Captain Snarf’s is closed, please stop by LongLine Grocery and get a frozen pizza.” Now you can use If/Else statements in Small Basic to help you!

The If/Else statement (also called the two-way If statement) lets you take one action when the condition’s true and another action when the condition’s false. Figure 8-2 illustrates the structure of this statement.

If the condition is true, Small Basic runs the statements in the If block (between the If and Else keywords). If the statement is false, Small Basic runs the Else block (between the Else and EndIf keywords). So Small Basic runs the statements in only one of the two blocks (either the If block or the Else block).

You can write your mom’s new instructions as shown in Listing 8-3:

![](img/4f18c322037ed1f8f46837dd6e5e99d0_116_0.png)

Figure 8-2: The structure and flowchart of the If/Else statement

```
1 'SnarfPizza2.sb
2 TextWindow.WriteLine("Is Snarf's Pizza open?")
3 TextWindow.WriteLine("Enter 1 (for open) or 2 (for closed): ")
4 status = TextWindow.ReadNumber()
5
6 If (status = 1) Then
7   TextWindow.WriteLine("You bought a delicious pizza!")
8 Else
9   TextWindow.WriteLine("You got a frozen pizza!")
10 EndIf
11 TextWindow.WriteLine("Time to go home!")
```

## Listing 8-3: Demonstrating the If/Else statement

If status = 1, meaning that Captain Snarf’s is open, you’ll buy a delicious pizza and go home. But if status is not 1 (Captain Snarf’s is not open), you’ll buy a frozen pizza from LongLine Grocery and go home.

Your mom's instructions assume that LongLine is always open and that you'll find what you're looking for. But what if the grocery store has run out of frozen pizzas? Stay tuned; you might receive another call from your mom to give you new instructions!

## TRY IT OUT 8-3

Complete the following program to create a brainteaser quiz. This program will surprise you with its answers. Be sure to get creative with the way you present the correct answers!

```
' BrainTeaser.sb
' Implements a fun quiz

' Asks first question
TextWindow.Write("If you take 2 apples from 3 apples, how many apples
do you have? ")
ans = TextWindow.ReadNumber()
If (ans = 1) Then
    TextWindow.Write("Correct. ")
Else
    TextWindow.Write("Nope. ")
EndIf
TextWindow.WriteLine("If you take 2 apples, then you have 2 apples!")
TextWindow.WriteLine("")

' Ask more fun questions here
```

- Here are some suggestions for the questions you can add:
- 1. How many inches of soil are in a hole 1-foot deep and 1-foot wide?
  [Answer: 0. Display: There is no soil in a hole]
- 2. Is a ton of gold heavier than a ton of feathers? (Yes or No)
  [Answer: No. Display: A ton of anything weighs a ton!]
- 3. How many 4-cent stamps are in a dozen?
  [Answer: 12. Display: There are always 12 in a dozen!]

## Nested If and If/Else Statements

The statements you write in the body of an If (or Else) block can be any kind of Small Basic statement, including another If or If/Else statement. Writing an If (or If/Else) statement inside another one creates a nested If statement (see Figure 8-3). The inner If statement can also include other If or If/Else statements, and the nesting can continue to any level you want. But be careful not to nest down too many levels, or you'll get lost in all the levels and might feel like Super Mario falling down an endless pit!

![](img/4f18c322037ed1f8f46837dd6e5e99d0_118_0.png)

Figure 8-3: Illustrating nested If and If/Else statements

You can use nested If statements when you need to perform multiple checks on the same variable or when you need to test multiple conditions. Let's look at an example that uses a nested If/Else block to test multiple conditions.

After hanging up with you, your mom thought LongLine Grocery might be out of frozen pizzas. So she calls you again and says, “Listen, if Captain Snarf’s is closed and LongLine doesn’t have any frozen pizzas, then get a bag of frozen chicken wings.” Listing 8-4 shows how to turn these instructions into code.

```
1 ' SnarfPizza3.sb
2 TextWindow.WriteLine("Is Snarf's Pizza Open?")
3 TextWindow.Write("Enter 1 (for open) or 2 (for closed): ")
4 status = TextWindow.ReadNumber()
5
6 If (status = 1) Then ' Snarf's is open
7   TextWindow.WriteLine("You bought a delicious pizza!")
8 Else ' Snarf's is closed, so you'll go to LongLine
9   TextWindow.WriteLine("Snarf's is closed. Try LongLine Grocery.")
10  hasPizza = Math.GetRandomNumber(2) ' Checks your luck
11  If (hasPizza = 1) Then
12    TextWindow.WriteLine("You got a frozen pizza!")
13  Else
14    TextWindow.WriteLine("You got a bag of frozen chicken wings!")
15  EndIf
16 EndIf
17 TextWindow.WriteLine("Time to go home!")
```

## Listing 8-4: Demonstrating nested if conditions

There it is—a nested If/Else statement! If Captain Snarf’s is closed, you run a nested If/Else statement to decide what to buy from the grocery store. Line 10 sets the variable hasPizza randomly to either 1 or 2. A 1 means that Longline still has frozen pizzas, and a 2 means the grocery store has run out. Run this program several times to see what you’ll pick up for dinner tonight.

But wait, your mom just realized that you might not have money, and she’s calling back: “Sorry, I forgot to tell you. If you don’t have enough money, just go to Steve’s house and have dinner there!” Now we have to add another level of nesting. Listing 8-5 shows you how to handle this situation:

```
1 ' SnarfPizza4.sb
2 TextWindow.Write("How many dollars do you have? ")
3 myMoney = TextWindow.ReadNumber()
4
5 If (myMoney >= 25) Then ' I have enough money
6   TextWindow.WriteLine("Is Snarf’s Pizza Open?")
7   TextWindow.Write("Enter 1 (for open) or 2 (for closed): ")
8   status = TextWindow.ReadNumber()
9
10 If (status = 1) Then ' Snarf’s is open
11   TextWindow.WriteLine("You bought a delicious pizza!")
12 Else ' Snarf’s is closed, so you’ll go to Longline
13   TextWindow.WriteLine("Snarf’s is closed. Try Longline Grocery.")
14   hasPizza = Math.GetRandomNumber(2) ' Checks your luck
15   If (hasPizza = 1) Then
16     TextWindow.WriteLine("You got a frozen pizza!")
17   Else
18     TextWindow.WriteLine("You got a bag of frozen chicken wings!")
19   EndIf
20 EndIf
21 Else ' I don’t have enough money
22   TextWindow.WriteLine("Go to Steve’s house for dinner ")
23   TextWindow.WriteLine("(it’s earthworm pizza night).")
24 EndIf
25 TextWindow.WriteLine("Time to go home!")
```

## Listing 8-5: More levels of nesting

Besides the fact that your mom cares about you, the point of the story is that the way you make decisions in a program is no different than how you make decisions in real life!
