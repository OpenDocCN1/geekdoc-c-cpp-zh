# LISTING 20.7 The Full Text of FunctionPasser.cpp

```
1: #include <iostream>
2: void square(int&, int&);
3: void cube(int, int&);
4: void swap(int&, int&);
5: void getVals(int&, int&);
6: void printVals(void (*)(int&, int&), int&, int&);
7: int main()
8: {
9:   int valOne=1, valTwo=2;
10: int choice;
11: bool fQuit = false;
12: void (*pFunc)(int&, int&);
13: while (fQuit == false)
14: {
15:   std::cout << "(0) Quit (1) Change Values "
16:   << " (2) Square (3) Cube (4) Swap: ";
17:   std::cin >> choice;
18:   switch (choice)
19:   {
20:   case 1:
21:     pFunc = getVals;
22:     break;
23:   case 2:
24:     pFunc = square;
25:     break;
26:   case 3:
27:     pFunc = cube;
28:     break;
29:   case 4:
30:     pFunc = swap;
31:     break;
32:   default:
33:     fQuit = true;
34:     break;
35:   }
36:   if (fQuit == true)
37:     break;
38:   printVals(pFunc, valOne, valTwo);
39: }
40: return 0;
41: }
42: void printVals(void (*pFunc)(int&, int&), int& x, int& y)
43: {
44:   std::cout << "x: " << x << " y: " << y << "\n";
45:   pFunc(x, y);
46:   std::cout << "x: " << x << " y: " << y << "\n";
47: }
54: void square(int &x, int &y)
55: {
```