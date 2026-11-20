In this chapter, you'll learn how to write While loops and use them to verify user input and make games. While loops are a powerful programming concept; once you master them, you'll be able to make all kinds of cool applications.

# When to Use While Loops

Let's say you want to make a number-guessing game that selects a random number between 1 and 100 and prompts a player to guess it. If the player's guess is wrong, the game tells them whether their guess was higher or lower than the secret number, and then it asks them to guess again. The game keeps asking them to guess the number until they get it right.

A For loop isn't the best choice to use here, because you don't know how many times it will take a player to guess the secret number. Maybe the player will get it right on the first try, or it might take 100 tries! While loops are perfect in cases like this one.

In the next section, you'll learn the While loop's syntax and use it to create your own number-guessing game.

# Writing a While Loop

Try out the code in Listing 14-1.

```
1 ' GuessMyNumber.sb
2 num = Math.GetRandomNumber(100) ' From 1 to 100
3 ans = 0 ' Any value that isn't equal to num
4 While (ans <> num) ' Repeats as long as the guess is wrong
5   TextWindow.Write("Enter your guess [1-100]: ")
6   ans = TextWindow.ReadNumber()
7   If (ans = num) Then
8     TextWindow.WriteLine("Player guessed correctly")
9     TextWindow.WriteLine("Good job! You get sprinkles!")
10  ElseIf (ans > num) Then
11    TextWindow.WriteLine("Too high. Lower your standards.")
12  Else
13    TextWindow.WriteLine("Too low. Aim for the stars!")
14  EndIf
15 EndWhile
```

# Listing 14-1: Number-guessing game

The program randomly selects a number from 1 to 100 and assigns it to num (line 2). Then a variable called ans, which will hold the player's guess, is created and set to 0 (line 3). We set this initial value to 0 because we need it to be different from the correct answer. Let's take a closer look at the first line of the While loop (line 4):

```
While (ans <> num)
```