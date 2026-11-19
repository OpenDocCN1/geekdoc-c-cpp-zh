```
```scala
class Rectangle(val width:Double,val height:Double) extends Shape {
  override def area:Double = width*height
  override def circumference:Double = 2.0*(width+height)
  override def draw(g:Graphics2D) {
    g.fill(new Rectangle2D.Double(0.0,0.0,width,height))
  }
}
```
```

```
```scala
class Circle(val radius:Double) extends Shape {
  override def area:Double = math.Pi*radius*radius
  override def circumference:Double = 2.0*math.Pi*radius
  override def draw(g:Graphics2D) {
    g.fill(new Ellipse2D.Double(0.0,0.0,2.0*radius,2.0*radius))
  }
}
```
```

Each of these classes takes some arguments and extends Shape, then overrides all of the methods of Shape.

We can now write code that takes an instance of Shape and pass it an instance of either Rectangle or Circle and it will work. The reason it will work is that inheritance guarantees us that any method we could call on an instance of Shape will be defined in the subtypes. Consider the following function and two calls to it.

```
```scala
def areaCircumferenceRatio(s:Shape):Double = {
  s.area/s.circumference
}
```
```

```
```scala
val circleCR = areaCircumferenceRatio(new Circle(5))
val rectCR = areaCircumferenceRatio(new Rectangle(4,5))
```
```

This is the heart of polymorphism, one piece of code that can work on multiple types. This is universal polymorphism because at any point in the future we could create a new subtype of Shape and it would work with this code as well.

As a general rule, inheritance should be used to represent an “is-a” relationship. In the examples we have seen so far, it seems quite natural to say that an apple is-a fruit or that a rectangle is-a shape. If you can not say that, then inheritance probably is not the construct you want to use. Instead, you should use composition. This is where you put an instance of the type as a member of some class instead of inheriting from it. To get the functionality, you make calls on that member. Composition is used to model a “has-a” relationship. We will see many examples of this type of construction later in the book. It should be emphasized that you do not want to abuse inheritance. The code-reuse aspect might seem great, but the subtyping should only be used when it makes sense.

The opposite is also true. There are times when you will have an is-a relationship and subtyping makes sense, but not all of the methods you would get through code-reuse fit. In those situations you should also refrain from using inheritance. An example of this is a square. Clearly a square is-a shape. In addition, a square is-a rectangle. That relationship can be expressed with the following one-line class.

```
```scala
class Square(length:Double) extends Rectangle(length,length)
```
```

Here the class Square takes one argument for the length of an edge. It extends Rectangle, and passes that length as both the height and the width arguments. As this example