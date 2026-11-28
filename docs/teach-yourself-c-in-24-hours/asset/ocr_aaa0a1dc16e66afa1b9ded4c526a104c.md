The declaration of a function pointer always includes the return type and parentheses indicating the type of the parameters, if any. The FunctionPointer program in Listing 20.5 illustrates the declaration and use of function pointers.

# LISTING 20.5 The Full Text of FunctionPointer.cpp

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
12:    bool fQuit = false;
13:
14:    int valOne = 1, valTwo = 2;
15:    int choice;
16:    while (fQuit == false)
17:    {
18:       std::cout << "(0) Quit (1) Change Values "
19:          << "(2) Square (3) Cube (4) Swap: ";
20:       std::cin >> choice;
21:       switch (choice)
22:       {
23:          case 1:
24:             pFunc = getVals;
25:             break;
26:          case 2:
27:             pFunc = square;
28:             break;
29:          case 3:
30:             pFunc = cube;
31:             break;
32:          case 4:
33:             pFunc = swap;
34:             break;
35:          default :
36:             fQuit = true;
37:             break;
38:       }
39:
40:       if (fQuit)
41:          break;
42:
43:       printVals(valOne, valTwo);
44:       pFunc(valOne, valTwo);
45:       printVals(valOne, valTwo);
46:    }
47:
48:    return 0;
49: }
50:
51: void printVals(int x, int y)
52: {
53:    std::cout << "x: " << x << " y: " << y << "\n";
```