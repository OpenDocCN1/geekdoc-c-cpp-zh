```
4 Circle circle(5);
5 cout << "circle.toString() returns " << circle.toString() << endl;
6
7 Rectangle rectangle(4, 6);
8 cout << "rectangle.toString() returns "
9 << rectangle.toString() << endl;
```

displays:

```
shape.toString() returns Geometric object
circle.toString() returns Circle object
rectangle.toString() returns Rectangle object
```

The code creates a GeometricObject in line 1. The toString function defined in GeometricObject is invoked in line 2, since shape's type is GeometricObject.

The code creates a Circle object in line 4. The toString function defined in Circle is invoked in line 5, since circle's type is Circle.

The code creates a Rectangle object in line 7. The toString function is invoked in line 9, since rectangle's type is Rectangle.

If you wish to invoke the toString function defined in the GeometricObject class on the calling object circle, use the scope resolution operator (::) with the base class name. For example, the following code

```
Circle circle(5);
cout << "circle.toString() returns " << circle.toString() << endl;
cout << "Invoke the base class's toString() to return "
<< circle.GeometricObject::toString();
```

displays:

```
circle.toString() returns Circle object
invoke the base class's toString() to return Geometric object
```

> **Note**
> In Section 6.7, "Overloading Functions," you learned about overloading functions. Overloading a function is a way to provide more than one function with the same name but with different signatures to distinguish them. To redefine a function, the function must be defined in the derived class using the same signature and same return type as in its base class.

+   15.9 What is the difference between overloading a function and redefining a function?
+   15.10 True or false? (1) You can redefine a private function defined in a base class. (2) You can redefine a static function defined in a base class. (3) You can redefine a constructor.

# 15.6 Polymorphism

Polymorphism means that a variable of a supertype can refer to a subtype object.

The three pillars of object-oriented programming are encapsulation, inheritance, and polymorphism. You have already learned the first two. This section introduces polymorphism.

First, let us define two useful terms: subtype and supertype. A class defines a type. A type defined by a derived class is called a subtype, and a type defined by its base class is called a supertype. Therefore, you can say that Circle is a subtype of GeometricObject and GeometricObject is a supertype for Circle.