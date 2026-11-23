Next, let's define a *function* in this class of object that will enable us to perform some *action* involving one or more of the attribute variables. A function defined inside a class is also known as a **method**.

Every Circle object should have a method (function) to draw the circle on the canvas using its column, row, and diameter attribute variables. We'll define a method named render() to perform this drawing. This render() method does not need to return a value, so we will declare its return type to be void. Also, no parameters are necessary for the render() method (function), because the three internal attribute variables we've defined—column, row, and diameter—provide all the information that is needed to draw the circle using a call to the ellipse() function, and these three variables can be used throughout the entire Circle class. Thus, inside the class, we write the definition of the render() method as follows:

```
```
class Circle
{
  int column;
  int row;
  int diameter;

  void render()
  {
    ellipse(column, row, diameter, diameter);
  }
}
```
```

Given our current Circle class definition, every object of type Circle will have a built-in method (function) named render(), which, when called, will cause that Circle object to be rendered on the canvas.

When working with objects, it is common practice to adopt a kind of perspective that treats each object as if it is a kind of “character” that has a mind of its own. From this perspective, instead of saying that we want to “call the object’s render() method,” we would say that we want to “ask the object to render itself” or to “ask the object to perform its render() method.”

We now have a Circle class that contains a general definition of what a Circle object is. Thus, we might say that the Circle class provides a kind of *blueprint* for any Circle object that we wish to create.

![](bbox=[0.393, 0.768, 0.603, 0.923])