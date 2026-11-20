# **TRY IT OUT 14-2**
Write a program that asks a user whether they think SpongeBob could become Santa, and then prompt them to enter Y (for yes) or N (for no). They can also enter y or n. Write a while loop that only accepts Y, y, N, or n as valid inputs. Then tell the user what they did wrong each time.

# Infinite Loops

If a while loop's condition doesn't become false, the loop runs forever, creating an *infinite loop*. Sometimes this can cause a problem, but sometimes infinite loops are useful, such as when you want to make a game run forever.

But how do you create an infinite loop in Small Basic? There are a few ways to do this, but here is a common shortcut that many Small Basic programmers use:

```
While ("True")
    TextWindow.WriteLine("Loop forever!")
EndWhile
```

In this code, the loop's condition is always true; the loop never stops, and it prints loop forever! forever. To see this in action, you'll program a simple program that quizzes kids on their addition skills. The complete code is in Listing 14-3. Run this program to see how it works:

```
1  ' AddTutor.sb
2  While ("True")
3      num1 = Math.GetRandomNumber(10) ' Sets num1 to a random number
4      num2 = Math.GetRandomNumber(10) ' Sets num2 between 1 and 10
5      correctAns = num1 + num2        ' Adds both numbers
6      TextWindow.Write("What is " + num1 + " + " + num2 + "? ")
7      ans = TextWindow.ReadLine()     ' User enters an answer
8      If (ans = correctAns) Then      ' Checks if the answer is correct
9          TextWindow.WriteLine("This is correct!")
10         TextWindow.WriteLine(" "     ' Gives the correct answer
11         TextWindow.WriteLine("Sorry. The answer is " + correctAns)
12     EndIf
13 EndWhile
```

# *Listing 14-3: A program that quizzes kids on their addition skills*

In lines 3 and 4, num1 and num2 are set to random numbers between 1 and 10. Line 5 adds them together to set the correct answer. Line 6 asks the user for the correct answer. Line 7 gets the user's answer. Line 8 checks whether the answer is true, and if it, line 9 tells them they're right. Otherwise, line 11 tells them the correct answer. The game runs forever. When the user wants to quit, they can close the application by clicking the X icon in the upper-right corner of the application's window.