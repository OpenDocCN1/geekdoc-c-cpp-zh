```
57: rX *= rX;
58: rY *= rY;
59: }

60: void cube(int &rX, int &rY)
61: {
62: int tmp;
63:
64: tmp = rX;
65: rX *= rX;
66: rY = rX * tmp;
67:
68: tmp = rY;
69: rY *= rY;
70: rX = rY * tmp;
71: }

72:
73: void swap(int &rX, int &rY)
74: {
75: int temp;
76: temp = rX;
77: rX = rY;
78: rY = temp;
79: }

80:
81: void getVals(int &rValOne, int &rValTwo)
82: {
83: std::cout << "New value for valOne: ";
84: std::cin >> rValOne;
85: std::cout << "New value for valTwo: ";
86: std::cin >> rValTwo;
87: }
```

Here's a sample run of the program:

```
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 1
x: 1 y:2
New value for valOne: 2
New value for valTwo: 3
x: 2 y:3
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 3
x: 2 y:3
x: 8 y: 27
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 2
x: 8 y: 27
x: 64 y:729
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 4
x: 64 y:729
x:729 y:64
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 0
(0) Quit (1) Change Values (2) Square (3) Cube (4) Swap: 0
```

On line 15, pFunc is declared to be a pointer to a function returning void and taking two parameters, both of which are integer references. On line 7, printVals is declared to be a function taking three parameters. The first is a pointer to a function