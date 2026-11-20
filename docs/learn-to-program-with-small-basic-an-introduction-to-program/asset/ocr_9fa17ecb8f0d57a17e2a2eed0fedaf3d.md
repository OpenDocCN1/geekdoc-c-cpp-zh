# Getting Started with Indexed Arrays

Let's say you want to write a program that takes four test scores from a user and then displays them along with their average value. Based on what you've learned so far, you might write a program like the one in Listing 15-1:

```
1 ' Average.sb
2 TextWindow.Write("Enter 4 scores. ")
3 TextWindow.WriteLine("Press <Enter> after each score.")
4 s1 = TextWindow.ReadNumber() ' Reads the 1st score
5 s2 = TextWindow.ReadNumber() ' Reads the 2nd score
6 s3 = TextWindow.ReadNumber() ' Reads the 3rd score
7 s4 = TextWindow.ReadNumber() ' Reads the 4th score
8 avg = (s1 + s2 + s3 + s4) / 4 ' Calculates the average
9 TextWindow.Write("Numbers: " + s1 + " " + s2 + " ")
10 TextWindow.WriteLine(s3 + " " + s4)
11 TextWindow.WriteLine("Average = " + avg)
```

# Listing 15-1: Storing scores in separate variables

This program prompts the user to enter four scores (lines 2–5). It reads these scores and saves them in the four variables s1, s2, s3, and s4 (lines 4–7). Then it computes the average (line 8), displays the four numbers on a single line (lines 9–10), and displays the computed average (line 11).

Now imagine that you want a user to input 100 scores instead of 4. Defining 100 variables and coping almost the same statement 100 times would take a long time. Well, Small Basic's array stores a collection of 100 values. Using an array, you don't have to create each variable separately. You can put all the values into one array variable. For example, you can read 10 scores a user enters and store them in one array using this loop:

```
For N = 1 To 10
score[N] = TextWindow.ReadNumber()
EndFor
TextWindow.WriteLine(score)
```

Instead of creating 10 variables, like s1, s2, and so on to s10, you create one array variable called score. To refer to each piece of data in the score array, you use the syntax score[N], where N is a variable that will take on the values 1 through 10. Writing score[N] is like writing score[1], score[2], ..., score[10], and the for loop increments N for you.

Run this code. After you enter 10 different numbers, Small Basic displays the score array, and you can see all 10 values stored in it (we'll show you a better way to display an array later in this chapter).

One other way to think of an array is as a collection of variables that share the same name. For example, the average rainfall in the 10 largest US cities could be saved in rainfall[1] through rainfall[10], and the daily sales for the 100 McDonalds in your area could be saved in sales[1] through sales[100]. Think of all the Happy Meals!