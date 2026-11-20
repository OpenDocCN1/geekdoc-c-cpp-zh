
```
77: temp = rX;
78: rX = rY;
79: rY = temp;
80: }
81:
82: void getVals(int &rValOne, int &rValTwo)
83: {
84: std::cout << "New value for valOne: ";
85: std::cin >> rValOne;
86: std::cout << "New value for valTwo: ";
87: std::cin >> rValTwo;
88: }
```

Here's a sample run of the program:

```
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 1
x: 1 y: 2
New value for valOne: 7
New value for valTwo: 9
x: 7 y: 9
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 3
x: 7 y: 9
x: 343 y: 729
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 2
x: 343 y: 729
x: 117649 y: 531441
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 4
x: 117649 y: 531441
x: 531441 y: 117649
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 0
```

On line 15, pFunc is declared to be a pointer to a function returning void and taking two parameters, both of which are integer references. On line 7, printVals is declared to be a function taking three parameters. The first is a pointer to a function that returns void but takes two integer references, and the second and third arguments to printVals are integer references. The user again is prompted which functions to call, then on line 42 printVals() is called.

There is a more readable way of writing this with typedef.

## Using typedef with Pointers to Functions

The construct void (*) (int&, int&) in the FunctionPasser program is cumbersome. You can use typedef to simplify this, by declaring a type VPF as a pointer to a function returning void and taking two integer references:

```
typedef void (*VPF) (int&, int&);
```

The pFunc variable is declared to be of type VPF:

```
VPF pFunc;
```

The member function printVals() is declared to take three parameters, a VPF and two integer references:

```
void printVals(VPF pFunc, int& x, int& y)
```

Remember that typedef creates a synonym; the only difference is readability.

## Pointers to Member Functions

Up to this point, all of the function pointers you've created have been for general, non-class functions. It also is possible to create pointers to functions that are members of classes.

To create a pointer to member function, use the same syntax as with a pointer to a function, but include the class name and the scoping operator (::). Therefore, if pFunc points to a member function of the class Shape, which takes two integers and returns void, the declaration for pFunc is the following:

```
void (Shape::*pFunc)(int, int);
```

Pointers to member functions are used in exactly the same way as pointers to functions, except that they require an object of the correct class on which to invoke them. The MemberPointer program in Listing 20.8 illustrates the use of pointers to member functions.

## LISTING 20.8 The Full Text of MemberPointer.cpp

```
1: #include <iostream>
2:
3: enum BOOL { FALSE, TRUE };
4:
5: class Mammal
6: {
7: public:
8: Mammal():age(1) { }
9: virtual ~Mammal() { }
10: virtual void speak() const = 0;
11: virtual void move() const = 0;
12: protected:
13: int age;
14: };
15:
16: class Dog : public Mammal
17: {
18: public:
19: void speak() const { std::cout << "Woof!\n"; }
20: void move() const { std::cout << "Walking to heel ...\n"; }
21: };
22:
23: class Cat : public Mammal
24: {
25: public:
26: void speak() const { std::cout << "Meow!\n"; }
27: void move() const { std::cout << "Slinking ...\n"; }
28: };
29:
30: class Horse : public Mammal
31: {
32: public:
33: void speak() const { std::cout << "Winnie!\n"; }
34: void move() const { std::cout << "Galloping ...\n"; }
35: };
36:
37: int main()
38: {
39: void (Mammal::*pFunc)() const = 0;
40: Mammal* ptr = 0;
41: int animal;
42: int method;
43: bool fQuit = false;
44:
45: while (fQuit == false)
46: {
47: std::cout << "(0) Quit (1) Dog (2) Cat (3) Horse: ";
48: std::cin >> animal;
49: switch (animal)
50: {
51: case 1:
52: ptr = new Dog;
53: break;
54: case 2:
55: ptr = new Cat;
56: break;
57: case 3:
58: ptr = new Horse;
59: break;
60: default:
61: fQuit = true;
62: break;
63: }
64: if (fQuit)
65: break;
66:
67: std::cout << "(1) Speak (2) Move: ";
68: std::cin >> method;
69: switch (method)
70: {
71: case 1:
72: pFunc = &Mammal::speak;
73: break;
74: default:
75: pFunc = &Mammal::move;
76: break;
77: }
78:
79: (ptr->*pFunc)();
80: delete ptr;
81: }
82: return 0;
83: }
```

The program asks users to choose a type of object and then the behavior (function) to call on that object. Here's one run:

```
(0) Quit (1) Dog (2) Cat (3) Horse: 1
(1) Speak (2) Move: 1
Woof!
(0) Quit (1) Dog (2) Cat (3) Horse: 2
(1) Speak (2) Move: 1
Meow!
(0) Quit (1) Dog (2) Cat (3) Horse: 3
(1) Speak (2) Move: 2
Galloping ...
(0) Quit (1) Dog (2) Cat (3) Horse: 0
```

On lines 5-14, the abstract data type Mammal is declared with two pure virtual functions, speak() and move(). Mammal is subclassed into Dog, Cat, and Horse, each of which overrides speak() and move().

The main() function asks the user to choose which type of animal to create, and then a new subclass of Animal is created and assigned to ptr in the switch block on lines 49-63.

The user is then prompted for which function to invoke and that function is assigned to the pointer pFunc. On line 79, the function chosen is invoked by the object created, by using the pointer ptr to access and pFunc to access the function.

Finally, on line 80, delete is called on the pointer ptr to return the memory set aside for the object to the heap.

## NOTE

There is no reason to call delete on pFunc because this is a pointer to code, not to an object on the heap. In fact, attempting to do so generates a compile-time error.

## Arrays of Pointers to Member Functions

As with pointers to functions, pointers to member functions can be stored in an array. The array can be initialized with the addresses of various member functions, and those can be invoked by offsets into the array. Listing 20.9 illustrates this technique.

## LISTING 20.9 The Full Text of MPFunction.cpp

```
1: #include <iostream>
2:
3: class Dog
4: {
5: public:
6:   void speak() const { std::cout << "Woof!\n"; }
7:   void move() const { std::cout << "Walking to heel ...\n"; }
8:   void eat() const { std::cout << "Gobbling food ...\n"; }
9:   void growl() const { std::cout << "Grrrrr!\n"; }
10: void whimper() const { std::cout << "Whining noises ...\n"; }
11: void rollOver() const { std::cout << "Rolling over ...\n"; }
12: void playDead() const { std::cout << "Rolling over ...\n"; }
13:   { std::cout << "Is this the end of Little Caesar?\n"; }
14: };
15:
16: typedef void (Dog::*PDF) () const;
17:
18: int main()
19: {
20:   const int maxFuncs = 7;
21:   PDF dogFunctions[maxFuncs] =
22:   {
23:     &Dog::speak,
24:     &Dog::move,
25:     &Dog::eat,
26:     &Dog::growl,
27:     &Dog::whimper,
28:     &Dog::rollOver,
29:     &Dog::playDead
30:   };
31:
32:   Dog* pDog = 0;
33:   int method;
34:   bool fQuit = false;
35:
36: while (!fQuit)
37: {
38: std::cout << "(0) Quit (1) Speak (2) Move (3) Eat (4) Growl\n";
39: std::cout << "(5) Whimper (6) Roll Over (7) Play Dead: ";
40: std::cin >> method;
41: if (method == 0)
42: {
43: fQuit = true;
44: break;
45: }
46: else
47: {
48: pDog = new Dog;
49: (pDog->*dogFunctions[method - 1])();
50: delete pDog;
51: }
52: std::cout << std::endl;
53: }
54: return 0;
55: }
```

This program produces the following output:

```
(0) Quit (1) Speak (2) Move (3) Eat (4) Growl
(5) Whimper (6) Roll Over (7) Play Dead: 3
Gobbling food ...

(0) Quit (1) Speak (2) Move (3) Eat (4) Growl
(5) Whimper (6) Roll Over (7) Play Dead: 5
Whining noises ...

(0) Quit (1) Speak (2) Move (3) Eat (4) Growl
(5) Whimper (6) Roll Over (7) Play Dead: 6
Rolling over ...

(0) Quit (1) Speak (2) Move (3) Eat (4) Growl
(5) Whimper (6) Roll Over (7) Play Dead: 1
Woof!

(0) Quit (1) Speak (2) Move (3) Eat (4) Growl
(5) Whimper (6) Roll Over (7) Play Dead: 0
```

On lines 3-14, the class Dog is created with seven member functions all sharing the same return type and signature. On line 16, a typedef declares PDF to be a pointer to a member function of Dog that takes no arguments, returns no values, and is const. This is the signature of the seven member functions of Dog.
