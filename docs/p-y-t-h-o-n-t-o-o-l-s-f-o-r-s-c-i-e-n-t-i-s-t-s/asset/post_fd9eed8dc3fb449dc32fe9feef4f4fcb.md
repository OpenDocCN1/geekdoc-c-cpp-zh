
Inline comments are distracting and should be used sparingly. They should never state the obvious and should add clarity. For example, some functions and methods come with non-intuitive argument values, like the built-in turtle module's screen() method, which sets up a drawing window. Normally, you pass it the size of the window that you want, in pixels, such as width=800, height=900, but to use the whole screen, you just pass it 1. An inline comment can make this clear:

```
screen.setup(width=1.0, height=1.0) # For fullscreen view.
```

An inline comment can also provide context to a variable assignment:

```
apogee = 25_500 # Highest point in the orbit.
```

Alternatively, the inline comment can provide a formatting tip:

```
url1 = https://www.python.org/ # Cut and paste from website address.
```

And here, the comment adds clarity to an argument in a user-defined function:

```
trajectory = rocket(dx=25, dy=-100) # Negative y moves down the screen.
```

You'll be tempted to use inline comments far more than they're really needed. In most cases, they can be avoided or minimized by using clear object names.

## Commenting-Out Code

Because Python ignores comments, you can use the # symbol to block the execution of some code. This can help you test and debug code by turning parts of it off and on.

For example, you might want your program to print out a good deal of information, but during development, these printouts can slow down the code and obscure other outputs that you want to see. While working on the code, you can comment-out these lines by turning them into comments, as follows:

```
# print(key_used)
# print(ciphertext)
# print(plaintext)
# print('Program complete.')
```

For convenience, you can highlight and comment-out blocks of code using keyboard shortcuts. In Spyder, you can see the shortcuts for your system by clicking File ▶ Edit on the top toolbar. For example, in Windows, you can toggle code on and off with CTRL-/. To comment out a block of code that includes an explanatory comment, use CTRL-4 to comment-out the block and CTRL-1 to restore it.

## TEST YOUR KNOWLEDGE

- 1. How many spaces should precede the hash mark of an inline comment?
  - a. 1
  - b. 2
  - c. 0
  - d. Inline comments should use triple quotes

- 2. True or false: Multiline comments are more readable if they use triple quotes.

- 3. In Python, the hash mark (#) denotes which of the following:
  - a. A comment
  - b. A number
  - c. A non-executable line of code
  - d. Weight in pounds

- 4. A good alternative to using inline comments is:
  - a. A multiline docstring
  - b. A single-line comment
  - c. Good naming conventions
  - d. Judicious use of constants

## Docstrings

A docstring is a triple-quoted string literal that occurs as the first statement in a module, function, class, or method definition. Because of this positioning and the use of triple quotes, various types of help tools can discover and display docstrings.

Docstrings usually consist of a summary line followed by a more elaborate description.

```
"""
A one-line summary.
"""
More info such as:
function summaries
method summaries
attribute summaries
exceptions raised
and so on
"""
```

Because the summary line can be used by automatic indexing tools, it should fit on one line and be separated from the rest of the docstring by a blank line. The summary line can be on the same line as the opening quotes or on the next line. Unless the entire docstring fits on a single line, you should place the closing quotes on a line by themselves. The docstring should be indented to the same level as the quotes at its first line.

When docstrings are properly set up, you can access them with the special `__doc__` attribute. To see an example using the pickle module that we used in Chapter 12, enter the following in the console:

```
In [1]: import pickle
```

```
In [2]: print(pickle.__doc__)
```

This will display the module's docstring:

```
Create portable serialized representations of Python objects.

See module copyreg for a mechanism for registering custom picklers.
See module pickletools source for extensive comments.

Classes:
Pickler
Unpickler

Functions:
dump(object, file)
dumps(object) -> string
load(file) -> object
loads(string) -> object

Misc variables:
__version__
format_version
compatible_formats
```

You can also see this in Spyder's Help pane, by typing `pickle` in the Object box (Figure 14-1).

![](img/3b0a354c7b79ca72ad906e36596b24ff_416_0.png)

Figure 14-1: The pickle module docstring displayed in Spyder's Help pane

For simple functions or methods, the docstring can consist entirely of the one-line summary. Even though this summary doesn't span multiple lines, you should still use triple quotes, as follows:

```
"""Accept number as n and return cube of n."""
```

This is about as terse as a docstring can get, but it's sufficient for simple functions and functions you define for your own use. However, if you plan to work to enterprise-scale code or contribute to open source projects, you'll want to follow the instructions in PEP 257, which covers docstring conventions (https://www.python.org/dev/peps/pep-0257/). Some of these cases can be quite elaborate, with docstrings several screens long.

In the sections that follow, we'll look at docstring conventions appropriate for scientists and engineers working alone or in close groups. In these cases, users will be applying the code more often than modifying it, and simple docstrings should address their needs.

## Documenting Modules

The docstring of a module should be placed at the top of the module above any import statements. The first line should describe the module's purpose. The rest of the docstring should generally list the classes, exceptions, functions, and any other objects that are exported by the module, with a one-line summary of each. It's okay if these summaries provide less detail than the summary line in the object's own docstring.

Here's how the pickle module's docstring looks in the actual code:

```
"""Create portable serialized representations of Python objects."""
```

See module copyreg for a mechanism for registering custom picklers.

See module pickletools source for extensive comments.

### Classes:

- Pickler
- Unpickler

### Functions:

- dump(object, file)
- dumps(object) -> string
- load(file) -> object
- loads(string) -> object

### Misc variables:

- __version__
- format_version
- compatible_formats

As modules become larger and more complex, their docstrings can become quite technical. This makes them difficult for beginners and non-developers to both write and read. For programs written for your own use or for that of your immediate team, simpler summaries might be appropriate. Here's a friendly module docstring (in bold) for the `mymath.py` module we wrote in Chapter 11:

```
"""
Functions to solve the quadratic equation and get the volume of a sphere.

Functions:
quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
"""
import math

def quad(a, b, c):
    x1 = (-b - (b**2 - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b**2 - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r**3
    return round(vol, 2)
```

You can get this documentation using __doc__ :

```
In [3]: import my_math

In [4]: print(my_math.__doc__)
```

```
Functions to solve the quadratic equation and get the volume of a sphere.

Functions:
quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
```

Likewise, the built-in help() function can retrieve this docstring with more information, including the location of the file:

```
In [5]: help(my_math)
```

```
Help on module my_math:

NAME

my_math - Functions to solve the quadratic equation and get the volume of a sphere.

DESCRIPTION

Functions:

quad(a, b, c) -> soln1, soln2
sphere_vol(radius) -> volume rounded to 2 decimal places
```
