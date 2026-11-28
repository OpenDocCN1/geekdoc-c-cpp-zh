# # LEVEL 19

# ## INFORMATION HIDING

# ### Speedrun

+   - Information hiding is where some details are hidden from the outside world while still presenting a public boundary that the outside world can still interact with.
+   - Class members should be marked **public** or *private* to indicate which of the two is intended.
+   - Data (fields) should be **private** in nearly all cases.
+   - Abstraction: when things are private, they can change without affecting the outside world. The outside world depends on the public parts, while anything private can change without problems.
+   - A third level is *internal*, which is meant to be used only inside the project.
+   - Classes and other types also have an accessibility level: `public class X { . . . }`

This level covers the next two fundamental concepts of object-oriented programming: information hiding and abstraction.

We just saw that with encapsulation, an object could be responsible for a part of the system, containing its own data in special variables called fields, and provide its own list of abilities in the form of methods.

Our second principle is a simple extension of encapsulation (treated as the same by some):
**Object-Oriented Principle #2: Information Hiding—Only the object itself should directly access its data.**

To illustrate why this matters, consider the code below:

```
```
class Rectangle
{
  public float _width;
  public float _height;
  public float _area;

  public Rectangle(float width, float height, float area)
  {
    _width = width;
    _height = height;
    _area = area;
```

```