
## LISTING 18.4 Continued

```
5: public:
6: Shape()
7: {
8:     virtual ~Shape() { }
9:     virtual long getArea() = 0;
10:     virtual long getPerim() = 0;
11:     virtual void draw() = 0;
12: private:
13: };
14:
15: void Shape::draw()
16: {
17:     std::cout << "Abstract drawing mechanism\n";
18: }
19:
20: class Circle : public Shape
21: {
22: public:
23:     Circle(int newRadius):radius(newRadius) {}
24:     ~Circle() {}
25:     long getArea() { return 3 * radius * radius; }
26:     long getPerim() { return 9 * radius; }
27:     void draw();
28: private:
29:     int radius;
30:     int circumference;
31: };
32:
33: void Circle::draw()
34: {
35:     std::cout << "Circle drawing routine here\n";
36:     Shape::draw();
37: }
38:
39: class Rectangle : public Shape
40: {
41: public:
42:     Rectangle(int newLen, int newWidth):
43:         length(newLen), width(newWidth) {}
44:     ~Rectangle() {}
45:     long getArea() { return length * width; }
46:     long getPerim() { return 2 * length + 2 * width; }
47:     virtual int getLength() { return length; }
48:     virtual int getWidth() { return width; }
49:     void draw();
50: private:
51:     int length;
52:     int width;
53: };
54:
55: void Rectangle::draw()
56: {
57:     for (int i = 0; i < length; i++)
58:     {
59:         for (int j = 0; j < width; j++)
60:             std::cout << " * ";
61:         std::cout << "\n";
62:     }
63:         Shape::draw();
64:     }
65:
66:     class Square : public Rectangle
67:     {
68:         public:
69:             Square(int len);
70:             Square(int len, int width);
71:             ~Square() { }
72:             long getPerim() { return 4 * getLength(); }
73:         };
74:
75:         Square::Square(int newLen):
76:             Rectangle(newLen, newLen)
77:         { }
78:
79:         Square::Square(int newLen, int newWidth):
80:             Rectangle(newLen, newWidth)
81:         {
82:             if (getLength() != getWidth())
83:                 std::cout << "\nError, not a square ... a rectangle?\n";
84:         }
85:
86:         int main()
87:         {
88:             int choice;
89:             bool fQuit = false;
90:             Shape * sp;
91:
92:             while (1)
93            {
94:                std::cout << "(1) Circle (2) Rectangle (3) Square (0) Quit : ";
95:                std::cin >> choice;
96:
97:                switch (choice)
98                {
99:                    case 1:
100:                      sp = new Circle(5);
101:                      break;
102:                  case 2:
103:                      sp = new Rectangle(4, 6);
104:                      break;
105:                  case 3:
106:                      sp = new Square(5);
107:                      break;
108:                  default:
109:                      fQuit = true;
110:                      break;
111:              }
112:
113:              if (fQuit)
114:                  break;
115:              sp->draw();
116:              std::cout << "\n";
117:          }
118:          return 0;
```

Again, the user is asked which shapes to create. Here's sample output:

```
(1) Circle (2) Rectangle (3) Square (0) Quit: 2
x X x X X
X x X x X
x X x X X
X x X x X
x X x X X
Abstract drawing mechanism!
(1) Circle (2) Rectangle (3) Square (0) Quit: 3
x X x X X
X x X x X
x X x X X
X x X x X
x X x X X
Abstract drawing mechanism!
(1) Circle (2) Rectangle (3) Square (0) Quit: 0
```

On lines 3–12, the abstract data type Shape is declared, with all three of its accessors declared to be pure virtual. Note that this is not necessary. If any one were declared pure virtual, the class would have been an ADT.

The getArea() and getPerim() methods are not implemented, but draw() is. Circle and Rectangle both override draw(); and both chain up to the base member function, taking advantage of shared functionality in the base class.

## Complex Hierarchies of Abstraction

At times, you will derive ADTs from other ADTs. It might be that you want to make some of the derived pure virtual functions nonpure and leave others pure.

If you create the Animal class, you can make eat(), sleep(), move(), and reproduce() pure virtual functions. Perhaps you derive Mammal and Fish from Animal.

On examination, you decide that every Mammal will reproduce in the same way, and so you make Mammal::reproduce() be nonpure, but you leave eat(), sleep(), and move() as pure virtual functions.

From Mammal you derive Dog, and Dog must override and implement the three remaining pure virtual functions so that you can make objects of type Dog.

What you say, as class designer, is that no Animal or Mammal objects can be instantiated, but that all Mammal objects can inherit the provided reproduce() method without overriding it.

The Animal class in Listing 18.5 illustrates this technique with a bare-bones implementation of these classes.

## LISTING 18.5 The Full Text of Animal.cpp

```
1: #include <iostream>
2:
3: enum COLOR { Red, Green, Blue, Yellow, White, Black, Brown };
4:
5: class Animal // common base to both horse and bird
6: {
7:   public:
8:     Animal(int);
9:     virtual ~Animal() { std::cout << "Animal destructor ...\n"; }
10:     virtual int getAge() const { return age; }
11:     virtual void setAge(int newAge) { age = newAge; }
12:     virtual void sleep() const = 0;
13:     virtual void eat() const = 0;
14:     virtual void reproduce() const = 0;
15:     virtual void move() const = 0;
16:     virtual void speak() const = 0;
17:
18:   private:
19:     int age;
20:
21:   };
22:
23: Animal::Animal(int newAge):
24:   age(newAge)
25:   {
26:     std::cout << "Animal constructor ...\n";
27:   }
28:
29: class Mammal : public Animal
30: {
31:   public:
32:     Mammal(int newAge):Animal(newAge)
33:     { std::cout << "Mammal constructor ...\n"; }
34:     virtual ~Mammal() { std::cout << "Mammal destructor ...\n"; }
35:     virtual void reproduce() const
36:     { std::cout << "Mammal reproduction depicted ...\n"; }
37:   };
38:
39: class Fish : public Animal
40: {
41:   public:
42:     Fish(int newAge):Animal(newAge)
43:     { std::cout << "Fish constructor ...\n"; }
44:     virtual ~Fish()
45:     { std::cout << "Fish destructor ...\n"; }
46:     virtual void sleep() const
47:     { std::cout << "Fish snoring ...\n"; }
48:     virtual void eat() const
49:     { std::cout << "Fish feeding ...\n"; }
50:     virtual void reproduce() const
51:     { std::cout << "Fish laying eggs ...\n"; }
52:     virtual void move() const
53:     { std::cout << "Fish swimming ...\n"; }
54:     virtual void speak() const { }
55:   };
56: class Horse : public Mammal
57: {
58:   public:
59:     Horse(int newAge, COLOR newColor):
60:         Mammal(newAge), color(newColor)
61:         { std::cout << "Horse constructor ...\n"; }
62:     virtual ~Horse()
63:         { std::cout << "Horse destructor ...\n"; }
64:     virtual void speak() const
65:         { std::cout << "Whinny!\n"; }
66:     virtual COLOR getColor() const
67:         { return color; }
68:     virtual void sleep() const
69:         { std::cout << "Horse snoring ...\n"; }
70:     virtual void eat() const
71:         { std::cout << "Horse feeding ...\n"; }
72:     virtual void move() const
73:         { std::cout << "Horse running ...\n"; }
74:
75:     protected:
76:         COLOR color;
77:     };
78:
79:     class Dog : public Mammal
80:     {
81:     public:
82:         Dog(int newAge, COLOR newColor ):
83:             Mammal(newAge), color(newColor)
84:             { std::cout << "Dog constructor ...\n"; }
85:         virtual ~Dog()
86:             { std::cout << "Dog destructor ...\n"; }
87:         virtual void speak() const
88:             { std::cout << "Woof!\n"; }
89:         virtual void sleep() const
90:             { std::cout << "Dog snoring ...\n"; }
91:         virtual void eat() const
92:             { std::cout << "Dog eating ...\n"; }
93:         virtual void move() const
94:             { std::cout << "Dog running...\n"; }
95:         virtual void reproduce() const
96:             { std::cout << "Dogs reproducing ...\n"; }
97:
98:     protected:
99:         COLOR color;
100:     };
101:
102:     int main()
103:     {
104:         Animal *pAnimal = 0;
105:         int choice;
106:         bool fQuit = false;
107:
108:         while (1)
109:         {
110:             std::cout << "(1) Dog (2) Horse (3) Fish (0) Quit: ";
111:             std::cin >> choice;
112:
113:             switch (choice)
114:             {
115:                 case 1:
116:                     pAnimal = new Dog(5, Brown);
```
