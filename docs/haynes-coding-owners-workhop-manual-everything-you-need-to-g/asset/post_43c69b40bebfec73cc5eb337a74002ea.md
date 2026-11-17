
## PYTHON BASICS

### Doing simple maths

So far we've used numerical variables like 'wallet' and 'purse', along with a string variable in the form of 'myname'. But up to this point, we haven't really done any varying with them – we haven't actually made much use of them as variables. We've just pushed some data into them and that's it. But variables really come to life when you start manipulating them – for example, using mathematical operations. Look at Listing 6:

```
LISTING 6:
1 a = 10
2 b = 5
3 c = a + b
4 print(c)
```

You may have already guessed what happens here, but just to be clear: we create two new numerical variables, called 'a' and 'b', and store the numbers 10 and 5 in them respectively. Next, we create another numerical variable called 'c', to which we assign 'a' added to 'b' (using the plus sign). Then we display the contents of 'c' on the screen – so 15 in this case.

> Tip
> As you write more elaborate programs, it's important to give variables useful names, like 'wallet' mentioned earlier. This helps if you write a lot of code and then come back to it later, when you may need to re-read it to work out what it does. But for short programs where variables are just used for testing, it's fine to use names like 'a' and 'b', as we do in Listing 6.

Python has many other mathematical operations as well, along with the plus one we've just looked at. For instance, you could replace line 3 in Listing 6 with all the variants in Listing 7:

```
LISTING 7:
1 c = a - b
2 c = a * b
3 c = a / b
4 c = a % b
```

Line 1 here is a subtraction (minus) operation, so the result of 10 minus 5 is, of course, 5. Line 2 uses the asterisk character – usually generated with Shift+8 on your keyboard – to perform multiplication, with the result being 50. Line 3 uses a forward slash which represents division, so the result of 10 divided by 5 is 2.

### Remainder

The final line in Listing 7, using the percentage (%) operator, is a bit special. This performs a modulo operation to find the remainder after a division. To see it in action, edit the first line in Listing 6 so that the variable 'a' takes on the value 13 rather than 10. Then use the modulo (%) operator in line 3, run the program and see the result. What happens?

Well, the answer this time is 3. This is because the modulo operation finds the remainder after performing a division. When we perform 13 modulo 5, we get a quotient of 2 (because two 5s fit into 13) and a remainder of 3. Note that it's possible to bunch multiple maths operations together, but be careful with the order:

```
LISTING 8:
1 a = 10
2 b = 5
3 c = 3
4 d = a + b * c
5 print(d)
```

What would you guess is the result of the maths done in line 4 – what gets stored in the 'd' variable? You may be tempted to say 45, which would make sense – after all, if you add 'a' to 'b', you get 15, and if you multiply that by 'c' (3), you get 45. But hold on a minute! When you run the program, you'll see that line 5 prints out 25 instead... This is due to something called 'operator precedence'. It's not something we have to concern ourselves with here, but it basically says that multiplication operations are more important than (or take precedence over) addition operations. So in line 4, Python decides to do the ‘b * c’ multiplication operation first, resulting in 15, which is then added to the 10 in ‘a’. Hence the result of 25.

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

Lines 2 and 3 do the same thing here: they take the contents of ‘a’ and add 5 to it. (Line 3 is just a shorthand version of line 2.) So they’re essentially saying: ‘a’ should now contain whatever already stored in ‘a’, but with another 5 added on top. You can use the shorthand version with other math operators as well, e.g. ‘a -= 5’ to subtract 5 from whatever stored in ‘a’.

## PYTHON BASICS

### Getting input

Almost every program of any significance will involve some kind of input from the user. This could be via keyboard presses, or mouse movements, or joystick movements. Unless you just want to draw pretty pictures on the screen, you’ll need to involve the user in some way, so let’s look at our options.

Python is equipped with various instructions we can use for displaying and inputting text. We’ve already seen one, ‘print’, and its counterpart for retrieving information from the user is the aptly named ‘input’.

Note that in programming parlance, the technical term for these instructions is ‘functions’ – because they’re a lot more powerful and versatile than simple instructions. We’ve already seen that you can use multiple parameters (pieces of data) with the ‘print’ function, for instance, like in Listing 5. (We will look at functions in more detail later in the book, including how to make your own.)

Anyway, back to input: let’s say we want to get the user’s name, and then print a welcome message back to him or her, using that name. We use Python’s built-in ‘input’ function like so:

![](img/1ce1cfa4b66d7134704755403865ddaf_26_0.png)

Here we have the first example of a Python function sending data back to us. Previously, when we were using ‘print’, we were just telling it what to do – we didn’t require anything back from it. But in this case, with ‘input’, we actually want to save the words that the user types somewhere. And a variable is the perfect place to do that.

So in Listing 11, we create a new text variable called username, and then assign to it the results of the 'input' function. This input function takes a parameter, which is a piece of text to be displayed before the prompt to type something in. So we tell Python's 'input' function to display 'Enter your name' on the screen, and then 'input' waits for the user to type something and hit the Enter key.

Following that, whatever the user typed is stored in the 'username' variable, and the program moves on to line 2. In that line, we print a piece of text followed by the contents of the 'username' variable, in a similar fashion to before.

![](img/1ce1cfa4b66d7134704755403865ddaf_27_0.png)

### Strings and numbers

Of course, you can use multiple 'input' functions in your code and print the results together – like in Listing 12, where we ask for the user's first name and last name separately, and then print them together.

### Listing 12

```
1 firstname = input("Enter your first name: ")
2 lastname = input("Enter your last name: ")
3 print("Welcome", firstname, lastname)
```

It's worth remembering that variables are temporary storage spaces, and can be used again and again. As your programs become longer and more complicated, you may want to re-use variables to save memory.

> Tip
> When you use the 'print' function, and you put commas between the pieces of data (the parameters), Python automatically puts a space between them when displaying them on the screen – like in Listing 12. If you don't want that, replace the commas with plus (+) symbols – so 'firstname, lastname' becomes 'firstname+lastname'. This displays the data exactly as it is, without any extra formatting.

For example, you might have a text variable called 'tmp_string' (temporary string) that you use to store input before doing something else with it. Once the job is done, you can use 'tmp_string' elsewhere in your program, without creating new variables each time. This can make your programs easier to read, and it means Python has fewer bits and bobs to keep track of as well.

Back to input: so far we've been working with text strings, like names, and Python's built-in 'input' function does a great job here. But what happens if we want to use numbers? What do you think is the problem with Listing 13?

### Listing 13

```
1 a = input("Enter a number: ")
2 b = input("And another: ")
3 print("The sum is", a + b)
```

This looks like it should make sense – in lines 1 and 2, we ask the user to input numbers, and we store them in the 'a' and 'b' variables respectively. In line 3, we use the 'print' function to display a message along with the sum of 'a' and 'b'. But try it – enter 10 at the first prompt, and 20 at the second. The message you'll see is 'The sum is 1020'. That's not right at all! What's going on here? Have we found a bug in Python?

Well, no. This is all because Python still thinks we're working with strings of text. When we enter '10' and '20', Python doesn't see those as actual numbers, but instead treats them as sequences of key presses or letters – so the letter '1' followed by the letter '0', or '2' followed by '0'. Python is simply joining the strings together – which is useful in some cases but not in others.

In order for Python to know we're working with real, specific numbers, we need to convert the results from the
