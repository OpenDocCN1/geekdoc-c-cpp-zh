
## LISTING 20.6 Continued

```
23: case 1:
24: pFuncArray[i] = getVals;
25: break;
26: case 2:
27: pFuncArray[i] = square;
28: break;
29: case 3:
30: pFuncArray[i] = cube;
31: break;
32: case 4:
33: pFuncArray[i] = swap;
34: break;
35: default:
36: pFuncArray[i] = 0;
37: }
38:
39: for (i = 0; i < maxArray; i++)
40: {
41: pFuncArray[i](valOne, valTwo);
42: printVals(valOne, valTwo);
43: }
44: return 0;
45: }
46:
47: void printVals(int x, int y)
48: {
49: std::cout << "x: " << x << " y: " << y << "\n";
50: }
51:
52: void square(int &rx, int &ry)
53: {
54: rx *= rx;
55: ry *= ry;
56: }
57:
58: void cube(int &rx, int &ry)
59: {
60: int tmp;
61: tmp = rx;
62: rx *= rx;
63: rx *= tmp;
64: tmp = ry;
65: ry *= ry;
66: ry *= tmp;
67: }
68:
69: void swap(int &rx, int &ry)
70: {
71: int temp;
72: temp = rx;
73: rx = ry;
74: ry = temp;
75: }
76:
77: void getVals(int &rValOne, int &rValTwo)
```

```
81: {
82:     std::cout << "New value for valOne: ";
83:     std::cin >> rValOne;
84:     std::cout << " New value for valTwo: ";
85:     std::cin >> rValTwo;
86: }
```

Here's sample output using five user-selected options:

```
(1) Change Values (2) Square (3) Cube (4) Swap: 1
(1) Change Values (2) Square (3) Cube (4) Swap: 2
(1) Change Values (2) Square (3) Cube (4) Swap: 3
(1) Change Values (2) Square (3) Cube (4) Swap: 4
(1) Change Values (2) Square (3) Cube (4) Swap: 2
New Value for valOne: 2
New Value for valOne: 2
New Value for valTwo: 3
x: 2 y: 3
x: 4 y: 9
x: 64 y: 729
x: 729 y: 64
x: 531441 y: 4096
```

In the for loop beginning on line 16, the user is asked to pick the functions to invoke. Each member of the array is assigned the address of the appropriate function. In the loop on lines 40-44, each function is invoked in turn. Line 42 executes the function whose address is stored in the pFuncArray array. The result is displayed after each invocation.

> As mentioned at the beginning of the book, these projects do not guard against invalid user input. If a value other than 1, 2, 3, or 4 is selected in the ArrayFunction program, it tries to call an undefined function on line 36 and falls with an error.

## Passing Pointers to Functions to Other Functions

The pointers to functions (and arrays of pointers to functions, for that matter) can be passed to other functions that may take action and then call the right function using the pointer.

For example, you might improve the ArrayFunction program by passing the chosen function pointer to another function (outside of main() ) that will display the values, invoke the function, and then show them again. The FunctionPasser program (Listing 20.7) shows how this is done.

## LISTING 20.7 The Full Text of FunctionPasser.cpp

```
1: #include <iostream>
2:
3: void square(int&, int&);
4: void cube(int, int&);
5: void swap(int&, int&);
6: void getVals(int&, int&);
7: void printVals(void (*) (int&, int&), int&, int&);
8:
9: int main()
10: {
11:   int valOne=1, valTwo=2;
12:   int choice;
13:   bool fQuit = false;
14:
15:   void (*pFunc)(int&, int&);
16:
17:   while (fQuit == false)
18:   {
19:     std::cout << "(0) Quit (1) Change Values "
20:       << " (2) Square (3) Cube (4) Swap : ";
21:     std::cin >> choice;
22:     switch (choice)
23:     {
24:       case 1:
25:         pFunc = getVals;
26:         break;
27:       case 2:
28:         pFunc = square;
29:         break;
30:       case 3:
31:         pFunc = cube;
32:         break;
33:       case 4:
34:         pFunc = swap;
35:         break;
36:       default:
37:         fQuit = true;
38:         break;
39:     }
40:     if (fQuit == true)
41:       break;
42:     printVals(pFunc, valOne, valTwo);
43:   }
44:
45:   return 0;
46: }
47:
48: void printVals(void (*pFunc)(int&, int&), int x, int y)
49: {
50:   std::cout << "x: " << x << " y: " << y << "\n";
51:   pFunc(x, y);
52:   std::cout << "x: " << x << " y: " << y << "\n";
53: }
54:
55: void square(int &rx, int &ry)
```

```
57:  rx *= rx;
58:  ry *= ry;
59: }
60:
61: void cube(int &x, int &y)
62: {
63:   int tmp;
64:
65:   tmp = rx;
66:   rx *= rx;
67:   rx = rx * tmp;
68:
69:   tmp = ry;
70:   ry *= ry;
71:   ry = ry * tmp;
72: }
73:
74: void swap(int &x, int &y)
75: {
76:   int tmp;
77:
78:   tmp = rx;
79:   rx = ry;
80:   ry = tmp;
81: }
82:
83: void getVals(int &rValOne, int &rValTwo)
84: {
85:   std::cout << " New value for valOne: ";
86:   std::cin >> rValOne;
87:   std::cout << " New value for valTwo: ";
88:   std::cin >> rValTwo;
89: }
```

Here is a sample run of the program:

```
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 1
x: 1 y:2
New value for valOne: 2
New value for valTwo: 3
x: 2 y:3
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 3
x: 2 y:3
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 2
x: 8 y: 27
x:64 y:729
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 4
x: 64 y:729
x:729 y:64
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 0
```

On line 15, pFunc is declared to be a pointer to a function returning void and taking two parameters, both of which are integer references. On line 7, printVals is declared to be a function taking three parameters. The first is a pointer to a function that returns void but takes two integer reference parameters, and the second and third arguments to printVals are integer references. The user is again prompted which functions to call, and then on line 42 printVals is called.

There is a more readable way of writing this with typedef.

## Using typedef with Pointers to Functions

The construct void (* (int&, int&) in the FunctionPasser program is cumbersome, at best. You can use typedef to simplify this, by declaring type VPF as a pointer to a function returning void and taking two integer references:

```
typedef void (*VPF) (int&, int&);
```

The pFunc variable is declared to be of type VPF:

```
VPF pFunc;
```

The member function printVals() is declared to take three parameters, a VPF and two integer references:

```
void printVals(VPF pFunc,int& x, int& y)
```

Remember that typedef creates a synonym; the only difference is readability.

## Pointers to Member Functions

Up until this point, all the function pointers you've created have been for general, nonclass functions. It also is possible to create pointers to functions that are members of classes.

To create a pointer to member function, use the same syntax as with a pointer to a function, but include the class name and the scoping operator (::). Therefore, if pFunc points to a member function of class Shape, which takes two integers and returns void, the declaration for pFunc is the following:

```
void (Shape::*pFunc) (int, int);
```

Pointers to member functions are used in exactly the same way as pointers to functions, except that they require an object of the correct class on which to invoke them. The MemberPointer program in Listing 20.8 illustrates the use of pointers to member functions.

## LISTING 20.8 The Full Text of MemberPointer.cpp

```
1: #include <iostream>
2:
3: enum BOOL {FALSE, TRUE};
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
40: Mammal * ptr = 0;
41: int animal;
42: int method;
43: bool fQuit = false;
44: while (fQuit == false)
45: {
46: std::cout << "(0) Quit (1) Dog (2) Cat (3) Horse: ";
47: std::cin >> animal;
48: switch (animal)
49: {
50: case 1:
51: ptr = new Dog;
52: break;
53: case 2:
54: ptr = new Cat;
55:
```
