# ## 19.2.4 Anonymous Classes

At some point in this chapter you might have been thinking back to some things from earlier in the book and wondering how they were related to inheritance. A code segment like the following might specifically come to mind.

```
```scala
val panel = new Panel {
  override def paint(g:Graphics2D) {
    ...
  }
}
```
```

This was the first situation where we saw the keyword override. As you just learned, that signifies that you are creating a class that provides an alternate implementation for some method. Though you did not know it at the time, this syntax is creating a new class, an ANONYMOUS CLASS. In this case, that new class inherits from Panel. You can think of it as being like this code.

```
```scala
class AnonymousPanelClass extends Panel {
  override def paint(g:Graphics2D) {
    ...
  }
}
```
```

```
val panel = new AnonymousPanelClass
```

In the first version, the compiler actually creates a new class with a name that includes characters you are not allowed to use in your program for class names so it is impossible to refer to the type you have created. Instead, you have to treat the new object as an instance of the supertype.

You will see that this type of thing is done a lot in Scala. Fortunately, the syntax for anonymous classes is so natural in Scala that you really think of what you are doing as inheritance. Instead you think it more like you are making a specialized instance of some type that has some additional functionality.

One place where the fact that you are in an anonymous class or some other nested class is when you try to use this. By default, this refers to the current instance of the most closely bound class. If you want to refer to the instance of a class that is wrapped around the code you are using, but is not the closest one, simply prefix this with the name of the bounding type you are interested in. So if the declaration of panel above was nested in some other class call GUIProgram, you could refer to the current instance of GUIProgram inside of the code you write for panel by using GUIProgram.this.

# ## 19.2.5 Abstract Classes

Let us now go back to the Shape example with its two subclasses. This version has a constant public color, but uses the call to super to provide uniform behavior.

```
```scala
class Shape(val color:Color) {
  def area:Double = 0.0
  def circumference:Double = 0.0
  def draw(g:Graphics2D) {
    g.setPaint(color)
  }
}
```
```