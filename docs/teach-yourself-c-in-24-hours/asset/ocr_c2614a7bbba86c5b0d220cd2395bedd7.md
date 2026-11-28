# LISTING 20.5 Continued

```
53: }
54: void square(int &rX, int &rY)
55: {
56:     rX *= rX;
57:     rY *= rY;
58: }
59:
60: void cube(int &rX, int &rY)
61: {
62:     int tmp;
63:     tmp = rX;
64:     rX *= rX;
65:     rX = rX * tmp;
66:     tmp = rY;
67:     rY *= rY;
68:     rY = rY * tmp;
69: }
70:
71: void swap(int &rX, int &rY)
72: {
73:     int temp;
74:     temp = rX;
75:     rX = rY;
76:     rY = temp;
77: }
78:
79: void getVals(int &rValOne, int &rValTwo)
80: {
81:     std::cout << "New value for valOne: ";
82:     std::cin >> rValOne;
83:     std::cout << "New value for valTwo: ";
84:     std::cin >> rValTwo;
85: }
```

Here's the output of FunctionPointer:

```
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 1
x: 1 y: 2
New value for valOne: 2
New value for valOne: 3
x: 2 y: 3
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 3
x: 2 y: 3
x: 8 y: 27
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 2
x: 8 y: 27
x: 64 y:729
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 4
x: 64 y:729
x:729 y: 64
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 0
```

On lines 3–6, four functions are declared, each with the same return type and signature, returning void and taking two references to integers.