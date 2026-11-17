'int' function. And Python has a dedicated function to convert called 'int':

```
LISTING 14:
1 first = input("Enter a number ")
2 second = input("And another ")
3 a = int(first)
4 b = int(second)
5 print("The sum is ", a + b)
```

Here we ask the user to input two numbers, and store them in the 'first' and 'second' variables. At this point, Python doesn't know (or care) about the type of data we've entered – it's just assuming everything is a text string so far. To fix this, we use the 'int' function, which takes one parameter, a text string variable, and returns (sends back) a proper number. So in lines 3 and 4, we create two new variables called 'a' and 'b', which are assigned the real numerical values contained in the 'first' and 'second' string variables respectively.

> **Tip**
> 
> What is this 'int' - what does it mean? It's short for 'integer', which is the mathematical term used to describe a whole number. Integers can be positive and negative numbers, without decimal places, so they can be used in places where you don't need superfine levels of detail. Take ages or dates, for instance – you don't say you're 42.3 years old, or it's the 12.8th of March. In these cases, whole integer numbers do the trick.

So when you run the program in listing 14, those two extra 'int' functions in lines 3 and 4 do the job of converting text strings into proper numbers. Then, in the 'print' function in line 5, we get the results of a real mathematical operation, and not just two text strings shoved next to each other. Another type of number that's commonly used is floating point. This is like an integer but has digits after a decimal point – e.g. 3.14159. You can use these in Python as well, but you need to make change the 'int' parts of lines 3 and 4, for instance, you would change the 'int' parts of lines 3

and 4 to be 'float' instead, and then you can use numbers with decimal places.

# A function in a function

Up until this point we've been using functions on their own – 'print', 'input' and 'int', supplying parameters to them and sometimes getting bits of data back. But it's actually possible to feed the results of one function directly into another – obviating the need for additional variables in the middle.

For instance, look back at Listing 14: wouldn't it be great if we could immediately convert the results of the 'input' functions in lines 1 and 2 into numbers, instead of having to create the extra 'a' and 'b' variables to store them? Well yes, that's certainly possible, like in Listing 15:

```
LISTING 15:
1 a = int(input("Enter a number: "))
2 b = int(input("And another: "))
3 print("The sum is ", a + b)
```

This is our most complicated program yet, and may look a bit baffling with all the brackets in various places. But to be clear how it works, let's go through line 1 – and from right to left, as that's how Python processes it.

The first thing Python runs is the 'input' function with the text string we specify. But instead of assigning the

![](bbox=[0.51, 0.63, 0.93, 0.88])

Listing 15 shows how to convert multiple string inputs into integer numbers, and display the sum of those