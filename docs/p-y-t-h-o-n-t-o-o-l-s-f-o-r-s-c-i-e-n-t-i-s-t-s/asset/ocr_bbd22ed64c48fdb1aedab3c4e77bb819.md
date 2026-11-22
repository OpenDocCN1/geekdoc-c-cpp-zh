in a list of directories given by the sys module's built-in sys.path variable. According to the documentation, this path is initialized from these locations:

+   - The directory containing the input script (or the current directory when no file is specified).
+   - PYTHONPATH (a list of directory names, with the same syntax as the shell variable PATH).
+   - The installation-dependent default (by convention including a site-packages directory, handled by the site module).

Going forward, we'll use the first option and store your custom modules in your project's directory. This will be the simplest and most straight-forward approach for beginners and non-developers such as scientists and engineers. However, the module will be available only to scripts run from the project directory. To use the module in other projects, you'll need to either copy the file to those directories or use one of the other options in the previous list. The easiest way is to add the path to the PATH variable, like so:

```
In [101]: import sys
In [102]: sys.path.append(r'C:/path/to/my_module')
```

The mymath module will contain functions for solving quadratic equations and for calculating the volume of a sphere. I'm going to save it in the spyder_proj_w_env project that we created in the “Creating a Project in an Existing Directory” on page 70. If you don't want to use this project, feel free to create your own project folder using the instructions in Chapter 4.

First, open the project by going to Spyder's top toolbar and then clicking Projects ▶ Open Project ▶ spyder_proj_w_env. You'll want to see Spyder's File Explorer, Text Editor, and IPython Console, such as it is presented in Figure 4-4.

Now, in the text editor, enter the following code:

```
import math

def quad(a, b, c):
    x1 = (-b - (b*b - 4 * a * c)**0.5) / (2 * a)
    x2 = (-b + (b*b - 4 * a * c)**0.5) / (2 * a)
    return x1, x2

def sphere_vol(r):
    vol = (4 / 3) * math.pi * r***3
    return round(vol, 2)
```

The quad() function accepts the standard a, b, and c coefficients for the quadratic equation as arguments. It then calculates and returns both