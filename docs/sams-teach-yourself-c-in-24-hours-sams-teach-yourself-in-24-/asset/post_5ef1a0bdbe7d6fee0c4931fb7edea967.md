
(1)Dog (2)Cat: 1
Mammal constructor ....
Dog constructor ....
Woof!
Uh oh, not a cat!
Mammal destructor ...
Meow
rrrrrrrrrrr
Mammal destructor ...
Woof!
Uh oh, not a cat!
Mammal destructor ...

On lines 38-45, the user is asked to choose to add either a Cat or a Dog object to the array of Mammal pointers. Line 50 walks through the array and, on line 52, each object's virtual speak() method is called. These functions respond polymorphically: Cats meow, and dogs say woof!

Cat objects should purr, but the purr() function must not be called on Dog objects. The dynamic_cast operator on line 54 ensures that the object is a Cat. When it is, the pointer will not equal null and passes the conditional test on line 55.

## Abstract Data Types

Often, you will create a hierarchy of classes together. For example, you might create a Shape class as a base class to derive a Rectangle and a Circle. From Rectangle, you might derive Square as a special case of Rectangle.

Each of the derived classes override the draw() method, the getArea() method, and so forth. Listing 18.3 illustrates a bare-bones implementation of the Shape class and its derived Circle and Rectangle classes.

## LISTING 18.3 The Full Text of Shape.cpp

```
1: #include <iostream>
2:
3: class Shape
4: {
5:   public:
6:     Shape() { }
7:     virtual ~Shape() { }
8:     virtual long getArea() { return -1; } // error
9:     virtual long getPerim() { return -1; }
10:    virtual void draw() { }
```

## LISTING 18.3 Continued

```
11: };
12:
13: class Circle : public Shape
14: {
15: public:
16:    Circle(int newRadius):radius(newRadius) {}
17:    Circle() {}
18:   long getArea() { return 3 * radius * radius; }
19:   long getPerim() { return 9 * radius; }
20:   void draw();
21: private:
22:   int radius;
23:   int circumference;
24: };
25:
26: void Circle::draw()
27: {
28:    std::cout << "Circle drawing routine here\n";
29: }
30:
31: class Rectangle : public Shape
32: {
33: public:
34:   Rectangle(int newLen, int newWidth):
35:     length(newLen), width(newWidth) {}
36:   virtual ~Rectangle() {}
37:   virtual long getArea() { return length * width; }
38:   virtual long getPerim() { return 2 * length + 2 * width; }
39:   virtual int getLength() { return length; }
40:   virtual int getWidth() { return width; }
41:   virtual void draw();
42: private:
43:   int width;
44:   int length;
45: };
46:
47: void Rectangle::draw()
48: {
49:   for (int i = 0; i < length; i++)
50:   {
51:     for (int j = 0; j < width; j++)
52:       std::cout << "x ";
53:     std::cout << "\n";
54:   }
55: }
56:
57: class Square : public Rectangle
58: {
59: public:
60:   Square(int len);
61:   Square(int len, int width);
62:   ~Square() {}
63:   long getPerim() { return 4 * getLength(); }
64: };
65:
66: Square::Square(int newLen):
67:   Rectangle(newLen, newLen)
68: {
69: }
70: Square::Square(int newLen, int newWidth):
71:   Rectangle(newLen, newWidth)
72: {
73:   if (getLength() != getWidth())
74:     std::cout << "Error, not a square ... a rectangle?\n";
75: }
76:
77: int main()
78: {
79:   int choice;
80:   bool fQuit = false;
81:   Shape * sp;
82:
83:   while (1)
84:   {
85:     std::cout << " (1) Circle (2) Rectangle (3) Square (0) Quit: ";
86:     std::cin >> choice;
87:
88:     switch (choice)
89:     {
90:       case 1:
91:         sp = new Circle(5);
92:         break;
93:       case 2:
94:         sp = new Rectangle(4, 6);
95:         break;
96:       case 3:
97:         sp = new Square(5);
98:         break;
99:
100:       default:
101:         fQuit = true;
102:         break;
103:     }
104:     if (fQuit)
105:       break;
106:
107:     sp->draw();
108:     std::cout << " \n";
109:   }
110:   return 0;
111: }
```

When run, this program asks the user one or more times to choose between creating a circle, rectangle or square. When 0 is chosen rather than a shape, it exits. Here's a look at the output for a run:

```
(1) Circle (2) Rectangle (3) Square (0) Quit: 2
X X X X X
X X X X X
X X X X X
X X X X X
X X X X X
(1) Circle (2) Rectangle (3) Square (0) Quit: 3
X X X X X
X X X X X
X X X X X
X X X X X
x x x x
x x x x
(1) Circle (2) Rectangle (3) Square (0) Quit: 0
```

On lines 3-11, the Shape class is declared. The getArea() and getPerim() member functions return an error value, and draw() takes no action. Only specific types of shapes such as circles and rectangle can be drawn; shapes as an abstraction cannot be drawn.

Circle derives from Shape and overrides the three virtual member functions. Note that there is no reason to add the word virtual, because that is part of their inheritance. But there is no harm in doing so either, as shown in the Rectangle class on lines 36-41.

Square derives from Rectangle, and it too overrides the getPerim() member function, inheriting the rest of the functions defined in Rectangle.

It is troubling, though, that it is possible to instantiate a Shape object, and it might be desirable to make that impossible. The Shape class exists only to provide an interface for the classes derived from it. It is an abstract data type, or ADT.

An abstract data type represents a concept (like shape) rather than an object (like circle). In C++, an ADT is always the base class to other classes, and it is not valid to make an instance of an ADT. Therefore, if you make Shape an ADT, it is not possible to make an instance of a Shape object.

## Pure Virtual Functions

C++ supports the creation of abstract data types with pure virtual functions. A pure virtual function is a virtual function that must be overridden in the derived class. A virtual function is made pure by initializing it with 0, as in the following: virtual void draw() = 0;

Any class with one or more pure virtual functions is an ADT, and it is illegal to instantiate an object of a class that is an ADT. Trying to do so causes a compile-time error. Putting a pure virtual function in your class signals two things to clients of your class:

- Don't make an object of this class; derive from it.
- Make sure to override the pure virtual function.

Any class that derives from an ADT inherits the pure virtual function as pure, and so must override every pure virtual function if it wants to instantiate objects. Therefore, if Rectangle inherits from Shape, and Shape has three pure virtual functions, Rectangle must override all three or it, too, will be an ADT.

A virtual function is declared to be abstract by writing = 0 after the function declaration, as in this statement:

```
virtual long getArea() = 0;
```

Here's a rewrite of the Shape class to be an abstract data type:

```
class Shape
{
public:
    Shape() {}
    virtual ~Shape() {}
    virtual long getArea() = 0;
    virtual long getPerim() = 0;
    virtual void draw() = 0;

private:
};
```

If this definition of Shape were substituted in lines 3-11 of Listing 18.3, it would become impossible to make an object of class Shape.

## Implementing Pure Virtual Functions

Typically, the pure virtual functions in an abstract base class are never implemented. Because no objects of that type are ever created, there is no reason to provide implementations, and the ADT works purely as the definition of an interface to objects that derive from it.

It is possible, however, to provide an implementation to a pure virtual function. The function can then be called by objects derived from the ADT, perhaps to provide common functionality to all the overridden functions.

The Shape2 program in Listing 18.4 defines Shape as an ADT and includes an implementation for the pure virtual function draw(). The Circle class overrides draw(), as it must, and then chains up to the base class function for additional functionality.

In this example, the additional functionality is simply an additional message displayed. A more robust graphical class could be set up as a shared drawing mechanism, perhaps setting up a window that all derived classes will use.

## LISTING 18.4 The Full Text of Shape2.cpp

```
1: #include <iostream>
2:
3: class Shape
4: {
```
