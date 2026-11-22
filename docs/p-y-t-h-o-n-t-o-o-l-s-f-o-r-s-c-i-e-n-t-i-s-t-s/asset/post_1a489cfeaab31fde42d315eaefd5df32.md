
Within the wrapper() function, we call the function we passed to the decorator (func), square its output, assign the resulting number to the result variable, and return result. Finally, we return the wrapper() function.

To use the square_it_again decorator, call it, pass it the function that you want to decorate (square_it()), and assign the result to a variable (square), which also represents a function:

```
In [3]: square = square_it_again(square_it)
```

```
In [4]: type(square)
Out[4]: Function
```

You can now call the new function and pass it an appropriate argument:

```
In [5]: print(square(3))
81
```

In this example, we manually called the decorator function. This demonstrated how decorators work, but it's a bit verbose and contorted. In the next section, we'll look at a more convenient method for using a decorator.

## Decorator Syntactic Sugar

In computer science, syntactic sugar is clear, concise syntax that simplifies the language and makes it "sweeter" for human use. The syntactic sugar for a decorator is the @ symbol, which must be immediately followed by the name of the decorator function. The next line must be the definition statement for the function or class being wrapped, as follows:

```
@decorator_func_name
def new_func():
    do something
```

In this case, decorator_func_name represents the decorator function, and new_func() is the function being wrapped. A class definition can be substituted for the def statement.

To see how it works, let's re-create our number-squaring example. Use the arrow key to bring up the previously defined square_it_again() function in the console. Because we must invoke the decorator before defining the function to be wrapped, we must rewrite the code in the reverse order compared to the previous example.

Now, add the decorator and define the square_it() function in the next line. Note that, when using the @ symbol, you use the decorator function name with no parentheses:

```
In [7]: @square_it_again
...: def square_it(x):
...: return x**2
```

To use the decorated function, simply call it and pass it a number:

```
In [8]: square_it(3)
Out[8]: 81
```

Notice that with the @ decorator we didn't need to use the square function, as in line 3.

If decorators make your head spin a little, don't worry. If you can type @dataclass, you can use dataclasses. This decorator modifies regular Python classes so that you can define them using shorter and sweeter syntax.

## Defining the Ship Class

To see the benefits of dataclasses, let's define a regular class and then repeat the exercise using a dataclass. Our goal will be to make generic ship objects that we can track on a simulation grid. For each ship, we'll need to supply a name, a classification (like "frigate"), a country of registry, and a location.

### Defining Ship as a Regular Class

To define a regular class called Ship, in the text editor, enter the following and then save it as ship_tracker.py:

```python
class Ship:
    def __init__(self, name, classification, registry, location):
        self.name = name
        self.classification = classification
        self.registry = registry
        self.location = location
        self.obj_type = 'ship'
        self.obj_color = 'black'
```

This code looks a lot like the Frigate class we defined earlier. This time, however, the __init__() method includes more parameters. All this data will need to be passed as arguments when instantiating an object based on this class.

Note how we're forced to duplicate code by repeating each parameter name, like classification, three times: once as a parameter and twice when assigning the instance attribute. The more data you need to pass to the method, the greater this redundancy.

In addition to the parameters passed to the initialization method, the Ship class includes two "fixed" attributes representing the object type and color. These are assigned using an equal sign, as with a regular class. Because these attributes are always the same for a given object, there's no need to pass them as arguments.

Now, let's instantiate a new ship object. Enter the following, save the file, and run it:

```python
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
print(garcia)
```

This created a US frigate named garcia at grid location (20, 15). But when you print the object, the output isn't very helpful:

```
<__main__.Ship object at 0x0000021F5FF501F0>
```

The issue here is that printing information on an object requires you to define additional dunder methods, like `__str__` and `__repr__`, that return string representations of objects for informational and debugging purposes. Another useful method is `__eq__`, which lets you compare instances of a class. The list of special methods in Python is long, but a few basic examples are listed in Table 13-1.

### Table 13-1: Basic Special Methods

| Special Method | Description |
|---|---|
| `__init__(self)` | Called when initializing an object from a class. |
| `__del__(self)` | Called to destroy an object. |
| `__repr__(self)` | Returns a printable string for the object to use in debugging. |
| `__str__(self)` | Returns a string for pretty-printing useful information about an object. If not implemented, `__repr__` is used instead. |
| `__eq__(self, other)` | Performs an equal to (==) comparison of two objects. |

Defining these methods for each class you write can become a burden, which is where dataclasses come in. Dataclasses automatically handle the redundancy issues around attributes and dunder methods.

### Defining Ship as a Dataclass

Now, let's define the Ship class again as a dataclass. Do this in a new file named `ship_tracker_dc.py` (for "ship tracker dataclass"):

```python
from math import dist
from dataclasses import dataclass
```

```python
@dataclass
class Ship:
    name: str
    classification: str
    registry: str
    location: tuple
    obj_type = 'ship'
    obj_color = 'black'
```

Start by importing the math and dataclass modules. We'll use the dist method from math to calculate the distance between ships, and dataclass to decorate our Ship class. To use dataclass, you'll need Python 3.8 or higher.

Next, prefix dataclass with the @ symbol to make it a decorator. Define the Ship class on the following line to let the decorator know it's wrapping this class.

Normally, the next step would be to define the __init__() method with self and other parameters, but dataclasses don't need this. The initialization is handled behind the scenes, removing the need for this code. You'll still need to list the attributes, however, but with a lot less redundancy than before.

For each attribute that must be passed as an argument, enter the attribute name, followed by a colon, followed by a type hint. A type hint, or type annotation, tells people reading your code what types of data to expect. Static analysis tools can use type hints to check your code for errors. Type hints were introduced in PEP 484 (https://www.python.org/dev/peps/pep-0484/).

A class variable with a type hint is called a field. The @dataclass decorator examines classes to find fields. Without a type hint, the attribute won't become a field in the dataclass. In this example, all the fields in the Ship class use the string data type (str), except for location, which uses a tuple (for a pair of x, y coordinates). For a reminder of some common data types see Table 7-5 on page 184.

> NOTE You can use default values with the type annotations. For example, location: tuple = (0, 0) will place new Ship objects at coordinates x = 0, y = 0 if none are specified when the object is created. When you use a default parameter, however, all subsequent parameters must have default values.

Because we don't need to pass the obj_type and obj_color attributes as arguments when creating a new object, we define them using an equal sign rather than a colon, and with no type hints. By assigning them as we would in a regular class, every Ship object will, by default, be designated a "ship" and have a consistent color attribute for plotting.

Dataclasses can have methods, just like regular classes. Let's define a method that calculates the Euclidean distance between two ships. The def statement should be indented four spaces relative to the class definition:

```python
def distance_to(self, other):
    distance = round(dist(self.location, other.location), 2)
    return str(distance) + ' ' + 'km'
```

The distance_to() method takes the current ship object and another ship object as arguments. It then uses the built-in dist method to get the distance between them. This method returns the Euclidean distance between two points (x and y), where x and y are the coordinates of that point. The distance is returned as str, so we can include a reference to kilometers.

Now, in the global scope with no indentation, create three ship objects, passing them the following information:

```python
garcia = Ship('Garcia', 'frigate', 'USA', (20, 15))
ticonderoga = Ship('Ticonderoga', 'destroyer', 'USA', (5, 10))
kobayashi = Ship('Kobayashi', 'maru', 'Federation', (10, 22))
```
