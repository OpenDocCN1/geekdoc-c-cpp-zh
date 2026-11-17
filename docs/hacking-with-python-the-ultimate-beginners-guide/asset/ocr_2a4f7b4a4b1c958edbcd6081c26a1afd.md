# # Functions

In Python, a function allows you to create a block of code that will be able to do an action. They are also reusable, which means that you can provide a name to that statement block and then run this block using the name that you assigned it anywhere in the program that you are building without any limit. In Python terms, this is called “calling the function”.

Functions are probably the most important component of a programming language. In Python, they are usually defined using the keyword def, followed by an identifier name for the function that you want to use. Take a look at this example:

```
def say_hello():
    # block belonging to the function
    print('hello world')
# End of function

say_hello() # call the function
say_hello() # call the function again
```

Save this as function1.py, and then run it at the interpreter prompt. You should see this output after doing so:

```
$ python function1.py
hello world
hello world
```

What happened here is that you are able to define the function say_hello, which has no parameters, which is the reason why there is no value stated inside the parentheses. Parameters are indicated in functions in order to include an input that you can use to pass different values to the function and get a specific result that you have in mind.

Also notice that you have managed to call the function two times in this exercise, which means that you did not have to write the entire code again for Python to repeat a particular action.

# ## Function Parameters

Functions are able to take in values that they will be able to use, which are called parameters. Parameters act similarly to variables, except that you are defining their values whenever you call the function and that you have already assigned values to them once you run the function.

Parameters are specified within a pair of parentheses when you are defining the function and are separated using commas. If you need to call the function in your code, you will need to supply the values in the same way. Also take note that when you are supplying value to your function while you are naming it, these values are called parameters; but when you are supplying values as you call the function, these values are called arguments. Take a look at this example: