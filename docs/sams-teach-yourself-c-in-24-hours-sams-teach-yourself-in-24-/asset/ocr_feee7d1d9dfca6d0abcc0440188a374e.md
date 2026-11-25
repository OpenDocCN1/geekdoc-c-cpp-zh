Again, the user is asked which shapes to create. Here's sample output:

```
(1) Circle (2) Rectangle (3) Square (0) Quit: 2
x x x x x
x x x x x
x x x x x
x x x x x
x x x x x
Abstract drawing mechanism!
(1) Circle (2) Rectangle (3) Square (0) Quit: 3
x x x x
x x x x
x x x x
x x x x
x x x x
x x x x
x x x x
Abstract drawing mechanism!
(1) Circle (2) Rectangle (3) Square (0) Quit: 0
```

On lines 3–12, the abstract data type Shape is declared, with all three of its accessors declared to be pure virtual. Note that this is not necessary. If any one were declared pure virtual, the class would have been an ADT.

The getArea() and getPerim() methods are not implemented, but draw() is. Circle and Rectangle both override draw(); and both chain up to the base member function, taking advantage of shared functionality in the base class.

# Complex Hierarchies of Abstraction

At times, you will derive ADTs from other ADTs. It might be that you want to make some of the derived pure virtual functions nonpure and leave others pure.

If you create the Animal class, you can make eat(), sleep(), move(), and reproduce() pure virtual functions. Perhaps you derive Mammal and Fish from Animal.

On examination, you decide that every Mammal will reproduce in the same way, and so you make Mammal::reproduce() be nonpure, but you leave eat(), sleep(), and move() as pure virtual functions.

From Mammal you derive Dog, and Dog must override and implement the three remaining pure virtual functions so that you can make objects of type Dog.

What you say, as class designer, is that no Animal or Mammal objects can be instantiated, but that all Mammal objects can inherit the provided reproduce() method without overriding it.

The Animal class in Listing 18.5 illustrates this technique with a bare-bones implementation of these classes.