![](bbox=[0.22, 0.05, 0.85, 0.31])

Figure 17-3: Using a nested For loop to access the elements of a matrix

It's time to turn your program over to your MI6 client. Here's a sample output of this program, but your output will most likely be different:

```
28 1 6
39 3 9
1 5 7 8
```

You can make matrices even more useful by programming them to accept user input. We'll look at how to do that next.

**TRY IT OUT 17-1**

In Listing 17-1, the numbers in the matrix are stored by rows. First, row 1 is filled, then row 2, and finally row 3. The reason is that we made the `r` loop (which represents rows) the outer loop, and the `c` loop (which represents columns) the inner loop. Change the program so it fills the matrix by columns instead of rows.

# A Matrix with User Input

Your MI6 client loves the program you built, but now they want to be able to enter certain numbers into the password matrix. You can easily change Listing 17-1 to take input from the user instead of using random numbers. Just replace line 4 with the following two lines:

```
TextWindow.Write("mat[" + r + "][" + c + "] = ")
mat[r][c] = TextWindow.ReadNumber()
```

The first statement prompts the user to enter an element in the matrix, and the second line reads and stores the user's entry. Make this change, and try it out to see how it works.