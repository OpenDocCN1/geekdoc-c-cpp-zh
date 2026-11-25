
We can load module in python using two ways:

- The import statement
- The from-import statement

For example, to import the math module, you would use the following command:

```
import math
```

This makes all of the functions and variables defined in the math module available for use in your script. Once a module is imported, you can call its functions by prefixing the function name with the name of the module. For example:

```
import math
x = math.sqrt(16)
print(x)
```

This would output the square root of 16, which is 4.0.

You can also import specific variables or functions from a module using the from keyword. For example, to import only the sqrt function from the math module, you would use the following command:

```
from math import sqrt
x = sqrt(16)
print(x)
```

This would also output 4.0.

## 7.7 Search Path of Module

In Python, when you import a module, the interpreter searches for it in a list of directories called the "module search path." The search path is stored in the sys.path variable, which is a list of strings. By default, the search path includes the directory containing the script being run, as well as several standard library directories and the site-packages directory of the current Python installation.

You can see the current module search path by importing the sys module and printing the value of sys.path. For example:

Code:7.5 : Illustrate the concept of search path by importing the sys module.

```
import sys
print(sys.path)
```

You can also add new directories to the module search path by modifying the sys.path variable. For example, to add a directory called my_modules to the search path, you would use the following command:

```
import sys
sys.path.append("my_modules")
```

This would allow you to import modules from the my_modules directory as if they were part of the standard library. It's also worth noting that you can use PYTHONPATH environment variable to specify additional directories to be searched for modules.

It's important to keep in mind that modifying the module search path can make your code less portable, as the modules you import may not be available on other systems or in other environments.

## 7.8 Module Reloading

In Python, when you import a module, the interpreter caches the module's code in memory. This means that if you make changes to the module's code and then re-import it, the changes will not be reflected in your script unless you explicitly reload the module. You can reload a module using the importlib.reload() function, which is part of the importlib module. This function takes a single argument, which is the module you want to reload. For example, to reload the math module, you would use the following command:

Code:7.6 : Illustrate the concept of reloading a module in python.

```
import importlib
importlib.reload(math)
```

It's important to note that reload() function only available in python3.4 and above. In python 2, you can use reload() function from imp module.

```
from imp import reload
reload(math)
```

It's worth noting that reloading a module can cause problems if the module's code has changed in such a way that it is no longer compatible with the code that is using it. It's always a good idea to test your code thoroughly after reloading a module to make sure that everything is still working as expected.

Additionally, it's not necessary to reload a module when you are developing and testing your code. Python interpreter automatically reloads the module when you run the code again.

## 7.9 The dir() Function

The dir() function in Python is used to find out the names of all attributes and methods associated with an object. It takes an object as its argument and returns a list of strings that contain the names of the attributes and methods of the object. For example, if you call dir(str), it will return a list of all the attributes and methods that can be used with strings. If you call dir() without any arguments, it returns a list of names in the current local scope or global scope.

The syntax of the dir() function is as follows:

```
dir([object])
```

Where object is an optional argument that specifies the object whose attributes and methods you want to display. If no argument is passed, dir() will display the names in the current local or global scope.

Here is an example of using dir() to display the attributes and methods of a list object:

```
>>> my_list = [1, 2, 3]
>>> dir(my_list)
['__add__', '__class__', '__contains__', '__delattr__', '__delitem__', '__dir__', '__doc__', '__eq__', '__format__', '__ge__', '__getattribute__', '__getitem__', '__gt__', '__hash__', '__iadd__', '__imul__', '__init__', '__init_subclass__', '__iter__', '__len__', '__lt__', '__mul__', '__ne__', '__new__', '__reduce__', '__reduce_ex__', '__repr__', '__reversed__', '__rmul__', '__setattr__', '__setitem__', '__sizeof__', '__str__', '__subclasshook__', '__append__', '__clear__', '__copy__', '__extend__', '__index__', '__insert__', '__pop__', '__remove__', '__reverse__', '__sort__']
```

## 7.10 Standard Modules

The Python Standard Library is a collection of modules that are included with the Python programming language. These modules provide a wide range of functionality and are designed to be easy to use and efficient. They are written in Python and are available for use in any Python program, without the need for additional installation. The Standard Library is organized into several sub-categories, such as built-in functions, data types, files and directories, internet and protocols, and many more.

Here is a table that provides a brief introduction to some of the most commonly used standard modules in Python:

| Module | Description |
| :--- | :--- |
| os | Provides a way to interact with the operating system and perform tasks such as navigating the file system, manipulating files and directories, and interacting with environment variables. |
| sys | Provides access to interpreter-specific functions and variables, such as the command-line arguments, the interpreter's version and build information, and the current working directory. |
| math | Provides mathematical functions and constants, such as trigonometric functions, logarithmic functions, and the mathematical constant pi. |
| random | Provides functions to generate pseudo-random numbers and perform random sampling from different distributions. |
| time | Provides functions to handle time, including the ability to get the current time, sleep, and convert between different time representations. |
| re | Provides regular expression matching operations, including functions to search for patterns in strings, split strings based on a pattern, and replace text based on a pattern. |
| json | Provides functions to encode and decode JSON data. |
| datetime | Provides classes for working with dates and times, including the ability to perform arithmetic with dates and times, and format dates and times as strings. |
| urllib | Provides functions to open URLs, including functions to retrieve data from the web, send data to the web, and handle cookies. |
| collections | Provides alternatives to built-in types that can be more efficient in certain cases, such as ordered dictionaries and defaultdicts. |

There are many more modules available in the Standard Library, and you can find more information about them in the Python documentation.

## 7.11 Python Packages

Python packages are collections of modules that provide additional functionality to the Python programming language. These modules can be imported into a Python script and used to perform specific tasks. Some popular Python packages include NumPy for scientific computing, Pandas for data manipulation, and Matplotlib for data visualization.

To use a package in your Python script, you first need to install it. The most common way to install a package is using pip, which is a package manager for Python. To install a package using pip, you can use the following command:

```
pip install package_name
```

Once a package is installed, you can import it into your script using the import statement. Here's an example of importing the NumPy package:

```
import numpy as np
```

In the above example numpy is the package name and np is the alias which we are giving to the package so that we don't have to write numpy everytime, instead we can use np.

Once a package is imported, you can use its functions and methods to perform various tasks. Here's an example of using the NumPy package to create an array:

Code: 7.7: Illustrate the concept of packages in python.

```
import numpy as np
# Create a 1-dimensional array
a = np.array([1, 2, 3, 4, 5])
# Print the array
print(a)
```

This will create an array with the values 1, 2, 3, 4, and 5, and print it out.

You can also import specific modules or functions from a package using the from statement, like this:

```
from numpy import array
a = array([1, 2, 3, 4, 5])
```

It is also possible to import multiple packages in a single import statement:

```
import numpy as np, pandas as pd
```

## 7.12 Summary

In this chapter, we covered the topic of creating modules, which are a type of user-defined function that can be reused across multiple scripts. We went over the concept of modules, how they are defined and created, and provided
