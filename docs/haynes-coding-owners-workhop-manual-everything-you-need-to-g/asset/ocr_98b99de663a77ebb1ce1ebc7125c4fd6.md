operations. So in line 4, Python decides to do the ‘b * c’ multiplication operation first, resulting in 15, which is then added to the 10 in ‘a’. Hence the result of 25.
To fix this, and to make the program clearer, we can place the first operation inside brackets, like so:

```
LISTING 9:
4 d = (a + b) * c
```

This makes it very clear – both to us, and to the Python interpreter – that only the results of ‘a’ added to ‘b’ should then be multiplied by ‘c’. So we get 45 as expected.
If you want to add raw numbers to a variable, there are a couple of ways to do it, like in Listing 10:

```
LISTING 10:
1 a = 10
2 a = a + 5
3 a += 5      Does the same as line 2
4 print(a)
```

Lines 2 and 3 do the same thing here: they take the contents of ‘a’ and add 5 to it. (Line 3 is just a shorthand version of line 2.) So they’re essentially saying: ‘a’ should now contain whatever already stored in ‘a’, but with another 5 added on top. You can use the shorthand version with other math operators as well, e.g. ‘a = 5’ to subtract 5 from whatever stored in ‘a’.

# PYTHON BASICS

# Getting input

Almost every program of any significance will involve some kind of input from the user. This could be via keyboard presses, or mouse movements, or joystick movements. Unless you just want to draw pretty pictures on the screen, you’ll need to involve the user in some way, so let’s look at our options.

Python is equipped with various instructions we can use for displaying and inputting text. We’ve already seen one, ‘print’, and its counterpart for retrieving information from the user is the aptly named ‘input’.

Note that in programming parlance, the technical term for these instructions is ‘functions’ – because they’re a lot more powerful and versatile than simple instructions. We’ve already seen that you can use multiple parameters (pieces of data) with the ‘print’ function, for instance, like in Listing 5. (We will look at functions in more detail later in the book, including how to make your own.)

Anyway, back to input: let’s say we want to get the user’s name, and then print a welcome message back to him or her, using that name. We use Python’s built-in ‘input’ function like so:

![](bbox=[0.5, 0.56, 0.95, 0.78])

Here we have the first example of a Python function sending data back to us. Previously, when we were using ‘print’, we were just telling it what to do – we didn’t require anything back from it. But in this case, with ‘input’, we actually want to save the words that the user types somewhere. And a variable is the perfect place to do that.