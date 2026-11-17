As we dive into section 4, your Python skills are starting to get well fleshed-out. You're now able to write programs that can process different types of data – whether built in to the program or supplied from the user via 'input' – and then act on the data accordingly using 'if' operations. In addition, you can repeat operations in various ways with loops. So far so good, but now it's time to explore another fundamental of programming, and one that applies to most major languages: functions.

Modularity in programming is essential when you start working on larger projects, and functions help you to achieve this modularity. In this way, instead of your program being a giant list of instructions with the odd 'if', 'while' and 'for' in there to change the flow, you can break up your program's functionality into separate pieces which can operate semi-independently. For instance, if you're working on a program to handle registrations for an event, you may want to separate out the bits of code that handle screen display, the bits that read and write data to your drive, and so forth.

By dividing up these tasks into individual, mostly self-contained, code chunks called functions, you can work on them separately, encourage others to work on them (without needing to know how the rest of the program works), and even re-use functions you create in your other programs. This is what modularity is all about – and it's a real timesaver in coding. We've already used some of Python's built-in functions like 'print' and 'input', so let's look at creating new ones from scratch.

# SAVE TIME WITH FUNCTIONS

# Creating simple functions

The best way to understand how functions work is to see one in action. In your text editor, enter the code in Listing 30 into 'test.py' as usual and then run it:

```
LISTING 30:
1 def say_hello():
2     print("Hello")
3
4 say_hello()
```

In order to create a function that we can use in our program, we first need to define it – hence the 'def' at the start of line 1. This tells Python: let's create a new function, and give it a name, in this case 'say_hello'. We also then put open and close brackets after the name, for reasons we'll come to in a moment. And finally, we end the line with a colon (:), which indicates the start of an indented

block of code, just like in the 'if' operations and 'while' loops we saw earlier.

And then the function's code begins! In our case, we just display a simple message on the screen. As with all code blocks, indentation is critical here: the function's code must have at least one level of indentation (i.e. four spaces) to distinguish it from the rest of the code. Of course, if you then decide to add 'if' operations and loops in the function, you will need to add further levels of indentation accordingly. Our 'say_hello' function clearly ends on line 2, because the code after it is not indented.

Now, it's very important to note here that the function isn't automatically executed by Python when we run this program. All we've done on lines 1 and 2 is define it – i.e. make Python aware of its existence. As far as Python is concerned, we have defined this function for our own use later on, but we may not even use it at all. If this particular program ended on line 2, and you ran it, nothing would happen.

So on line 4, we execute – or 'call' – our function, to make Python process it. We simply place the name of the function along with the brackets. When Python reads line 4, it thinks: OK, time to execute 'say_hello' that was