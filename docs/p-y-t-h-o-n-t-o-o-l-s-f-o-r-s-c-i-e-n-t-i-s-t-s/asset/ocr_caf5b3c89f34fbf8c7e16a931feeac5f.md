```
FUNCTIONS
quad(a, b, c)
sphere_vol(r)
FILE
C:\Users\hamna\spyder_proj_w_env\code\my_math.py
```

This docstring gives the user a nice overview of the `my_math` module.
Don't worry that the description of the functions is a little sparse. As you'll
see in a later section, functions get their own docstrings, in which you can
expand on the function's purpose, parameters, outputs, and so on.

# Documenting Classes

The docstring for a class should follow the same pattern as a module-level
docstring. It should summarize the class behavior and list the public methods
and instance variables. Any subclasses, constructors, and methods
should have their own docstrings. You should insert a blank line after all
docstrings that document a class.

Here's an example of a docstring for a Starship class:

```
class Starship:
"""
A class to represent a starship.
---
Attributes
---
name : str
    name of the ship
torpedoes : int
    number of photon torpedoes
phasers : int
    number of phaser banks
crew : int
    number of crew members
Methods
---
info():
    Print the ship's attributes.

fire_all():
    Return the sum of the weapon attributes as an integer.
"""
```

This docstring is simple, but that's okay because one of the main uses
of docstrings is to provide dynamic hints when using the class (see Figure
13-4). Consequently, you'll want to present the information as concisely
as possible.