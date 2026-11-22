If you don't have your own programming style, the one in this book is a good starting place. However, if your team leader or teacher requires another style, adapt to it. Regardless of the specific style guidelines you use, it makes a lot of sense to indent your code, place comments liberally throughout your program, and use whitespace to make your program easier to read and debug.

![](bbox=[0.065, 0.295, 0.175, 0.375])

Do not put a semicolon at the end of the if line. The following code prints “we must be near a black hole.”

```
```
if ("day" == "night") : {
    print "we must be near a black hole";
} // end if
```
```

When the processor sees the semicolon following (“day” = = “night”), it thinks there is no code to evaluate if the condition is true. The condition is effectively ignored. Essentially, the braces indicate that an entire group of lines is to be treated as one structure, and that structure is part of the current logical line.

# ## WORKING WITH NEGATIVE RESULTS

The Ace program shows how to write code that handles a condition. Much of the time, you want the program to do one thing if the condition is true, and something else if it’s false. Most languages include a special variant of the if statement to handle exactly this type of contingency.

# ## DEMONSTRATING THE ACE OR NOT PROGRAM

The Ace or Not program is built from the Ace program, but it has an important difference, as you can see from Figures 3.5 and 3.6.