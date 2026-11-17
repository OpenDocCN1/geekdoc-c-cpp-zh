```
def maximum(x, y):
    if x > y:
        return x
    elif x == y:
        return 'The numbers are equal'
    else:
        return y

print(maximum(2, 3))
```

Save this code as function_return.py and then run it at the interpreter prompt. You should get the following output:

```
$ python function_return.py
3
```

# DocStrings

Python comes with a cool feature called docstrings, which is a tool that you can use to document the code that you are creating and make it easier to understand. You can also get a docstring from a function while the code is already running. Take a look at this example:

```
def print_max(x, y):
    '''Prints the maximum of two numbers.
    The two values must be integers.'''
    # convert to integers, if possible
    x = int(x)
    y = int(y)

    if x > y:
        print(x, 'is maximum')
    else:
        print(y, 'is maximum')

print_max(3, 5)
print(print_max.__doc__)
```

Save this code as function_docstring.py and then run it on the interpreter prompt. You should get the following output:

```
$ python function_docstring.py
5 is maximum
Prints the maximum of two numbers.
The two values must be integers.
```

What happened here is that you are able to view the docstring for the function that you have used, which is the first string on the initial logical line. Take note that docstrings can also be used in classes and modules.