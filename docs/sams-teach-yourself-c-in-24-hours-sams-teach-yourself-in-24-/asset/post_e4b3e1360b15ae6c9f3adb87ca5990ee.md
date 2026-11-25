
all the String accessors, such as getFirstName(), return a constant reference.
Because operator+ can't be a const function because it changes the object it is called on, attempting to write the following causes a compile-time error:

```
String buffer = edie.getFirstName() + edie.getLastName();
```

The getFirstName() function returns a constant String; you can't call operator+ on a constant object.

To fix this, overload getFirstName() to be non-const:

```
const String& getFirstName() const { return firstName; }
String& getFirstName() { return firstName; }
```

Note that the return value is no longer const and that the member function itself is no longer const. Changing the return value is not sufficient to overload the function name; you must change the constancy of the function itself. Because both a const and a non-const version are provided, the compiler invokes the const version wherever possible (for example, when a client calls getFirstName() and the non-const version as needed (for example, when invoked with operator+).

> It is important to note that the user of an Employee class pays the price of each
> of those String objects every time one is constructed or a copy of the Employee
> is made.

## Copying by Value Versus by Reference

When you pass Employee objects by value, all their contained strings are copied as well, and therefore copy constructors are called. This is very expensive; it takes up memory and it takes time.

When you pass Employee objects by reference using pointers or references, all this is saved. This is why C++ programmers work hard never to pass anything larger than a few bytes by value.

## Friend Classes and Functions

Sometimes you will create classes together, as a set. These paired classes might need access to one another's private members, but you might not want to make that information public.

If you want to expose your private member data or functions to another class, you must declare that class to be a friend. This extends the interface of your class to include the friend class.

This friendship cannot be transferred and is not inherited. It is also not commutative. Assigning Class1 to be a friend of Class2 does not make Class2 a friend of Class1.

Declarations of friend classes should be used with extreme caution. If two classes are inextricably entwined, and one must frequently access data in the other, there might be good reason to use this declaration. It is often just as easy to use public accessors instead. Doing so allows you to change one class without having to recompile the other.

At times, you will want to grant the friend level of access not to an entire class, but only to one or two functions of that class. You can do this by declaring the member functions of the other class to be friends, instead of declaring the entire class to be a friend. In fact, you can declare any function, whether or not it is a member function of another class, to be a friend function.

## Pointers to Functions

Just as array name is a constant pointer to the first element of the array, a function name is a constant pointer to the function. It is possible to declare a pointer variable that points to a function, and to invoke the function by using that pointer. This can prove very useful; it allows you to create programs that decide which functions to invoke based on user input.

The only tricky part about function pointers is understanding the type of the object being pointed to. A pointer to int points to an integer variable, and a pointer to a function must point to a function of the appropriate return type and signature.

In the declaration

```
long (*funcPtr) (int);
```

The funcPtr variable is declared to be a pointer that points to a function that takes an integer parameter and returns a long. The parentheses around *funcPtr are necessary because the parentheses around int have higher precedence than the indirection operator (*). Without the first parenthesis, this would declare a function that takes an integer and returns a pointer to a long.

Examine these two declarations:

```
long * func (int);
long (*funcPtr) (int);
```

The first, func(), is a function taking an integer and returning a pointer to a variable of type long. The second, funcPtr, is a pointer to a function taking an integer and returning a variable of type long.

The declaration of a function pointer always includes the return type and parentheses indicating the type of the parameters, if any. The FunctionPointer program in Listing 20.5 illustrates the declaration and use of function pointers.

### LISTING 20.5 The Full Text of FunctionPointer.cpp

```
1: #include <iostream>
2: 
3: void square(int&, int&);
4: void cube(int&, int&);
5: void swap(int&, int&);
6: void getVals(int&, int&);
7: void printVals(int, int);
8: 
9: int main()
10: {
11:    void (*pFunc)(int&, int&);
12:    bool quit = false;
13: 
14:    int valOne = 1, valTwo = 2;
15:    int choice;
16:    while (quit == false)
17:    {
18:       std::cout << "(0) Quit (1) Change Values "
19:          << "(2) Square (3) Cube (4) Swap: ";
20:       std::cin >> choice;
21:       switch (choice)
22:       {
23:       case 1:
24:          pFunc = getVals;
25:          break;
26:       case 2:
27:          pFunc = square;
28:          break;
29:       case 3:
30:          pFunc = cube;
31:          break;
32:       case 4:
33:          pFunc = swap;
34:          break;
35:       default:
36:          quit = true;
37:          break;
38:       }
39: 
40:       if (quit)
41:          break;
42: 
43:       printVals(valOne, valTwo);
44:       pFunc(valOne, valTwo);
45:       printVals(valOne, valTwo);
46:   }
47: 
48:   return 0;
49: }
50: 
51: void printVals(int x, int y)
52: {
53:    std::cout << "x: " << x << " y: " << y << "\n";
54: }
55:
56: void square(int &RX, int &RY)
57: {
58: RX *= RX;
59: RY *= RY;
60: }
61:
62: void cube(int &RX, int &RY)
63: {
64: int tmp;
65: 
66: tmp = RX;
67: RX *= RX;
68: RX *= RX * tmp;
69: 
70: tmp = RY;
71: RY *= RY;
72: RY *= RY * tmp;
73: }
74:
75: void swap(int &RX, int &RY)
76: {
77: int temp;
78: temp = RX;
79: RX = RY;
80: RY = temp;
81: }
82:
83: void getVals(int &ValOne, int &ValTwo)
84: {
85: std::cout << "New value for ValOne: ";
86: std::cin >> ValOne;
87: std::cout << "New value for ValTwo: ";
88: std::cin >> ValTwo;
89: }
```

Here's the output of FunctionPointer:

```
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 1
x: 1 y:2
New value for ValOne: 2
New value for ValTwo: 3
x: 2 y:3
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 3
x: 8 y: 27
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 2
x: 64 y: 729
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 4
x: 64 y: 729
x: 729 y: 64
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 0
```

On lines 3–6, four functions are declared, each with the same return type and signature, returning void and taking two references to integers.

On line 11, pFunc is declared to be a pointer to a function that returns void and takes two integer reference parameters. Any of the previous functions can be pointed to by pFunc. The user is repeatedly offered the choice of which function to invoke, and pFunc is assigned accordingly. On lines 43-45, the current values of the two integers are displayed, the currently assigned function is invoked, and then the values are printed again.

The pointer to a function does not need to be dereferenced, although you are free to do so. Therefore, if pFunc is a pointer to a function taking an integer and returning a variable of type long, and you assign pFunc to a matching function, you can invoke that function with either

```
pFunc(x);
```

or

```
(*pFunc)(x);
```

The two forms are identical. The former is just a shorthand version of the latter.

## Arrays of Pointers to Functions

Just as you can declare an array of pointers to integers, you can declare an array of pointers to functions returning a specific value type and with a specific signature. The ArrayFunction program in Listing 20.6 demonstrates this.

### LISTING 20.6 The Full Text of ArrayFunction.cpp

```
1: #include <iostream>
2:
3: void square(int&, int&);
4: void cube(int&, int&);
5: void swap(int&, int&);
6: void getVals(int&, int&);
7: void printVals(int, int);
8:
9: int main()
10: {
11:   int valOne=1, valTwo=2;
12:   int choice, i;
13:   const int maxArray = 5;
14:   void (*pFuncArray[maxArray])(int&, int&);
15:
16:   for (i=0; i < maxArray; i++)
17:   {
18:     std::cout << "(1) Change Values "
19:           << "(2) Square (3) Cube (4) Swap ";
20:     std::cin >> choice;
21:     switch (choice)
22:     {
```
