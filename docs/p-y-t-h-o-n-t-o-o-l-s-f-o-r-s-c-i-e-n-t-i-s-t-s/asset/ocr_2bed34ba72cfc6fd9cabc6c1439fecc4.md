out of the box, and many of the common things you do in a class, like instantiating properties based on the arguments passed to the class, can be reduced to a few basic instructions.

NOTE Code linters will typically complain if you use more than seven or so instance attributes in a class. This seems to contradict the purpose of a dataclass, which is to store data. In addition, this limit can be difficult to honor in the scientific domain, where many attributes are often needed. Although the linter recommendations can be ignored, you should still strive to limit the number of instance attributes per class to reduce complexity. You might be able to treat some as class attributes, move others into parent classes, merge some into a single attribute, and so on.

# Using Decorators

Dataclasses are implemented using a helpful and powerful Python tool called a decorator. A decorator is a function designed to wrap around (encapsulate) another function or class to alter or enhance the wrapped object's behavior. It lets you modify the behavior without permanently changing the object. Decorators also let you avoid duplicating code when you're running the same process on multiple functions, such as checking memory use, adding logging, or testing performance.

# Decorator Basics

To see how decorators work, let's define a function that squares a number. Then, we'll define a decorator function that squares that result. Enter the following in the console:

```
In [1]: def square_it(x):
    ...:     return x**2
```

```
In [2]: def square_it_again(func):
    ...:     def wrapper(*args, **kwargs):
    ...:         result = (func(*args, **kwargs))**2
    ...:         return result
    ...:     return wrapper
```

The first function, square_it(), takes a number, represented by x, and returns its square. The second function, square_it_again(), will serve as a decorator to the first function and is a little more complicated.

The decorator function has a fun parameter, representing a function. Because functions are objects, you can pass a function to another function as an argument and even define a function within a function. When we call this decorator function, we'll pass it the square_it() function as an argument.

Next, we define an inner function, which we'll call wrapper(). Because square_it() takes an argument, we need to set up the inner function to handle arguments by using the special positional and keyword arguments *args and **kwargs.