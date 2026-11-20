```
13:  const int maxArray = 5;
14:  void (*pFuncArray[maxArray])(int&, int&);
15:
16:  for (i=0;i < maxArray; i++)
17:  {
18:    std::cout << " (1) Change Values "
19:    << " (2) Square (3) Cube (4) Swap: ";
20:    std::cin >> choice;
21:    switch (choice)
22:    {
23:    case 1:
24:      pFuncArray[i] = getVals;
25:      break;
26:    case 2:
27:      pFuncArray[i] = square;
28:      break;
29:    case 3:
30:      pFuncArray[i] = cube;
31:      break;
32:    case 4:
33:      pFuncArray[i] = swap;
34:      break;
35:    default:
36:      pFuncArray[i] = 0;
37:    }
38:  }
39:
40:  for (i = 0; i < maxArray; i++)
41:  {
42:    pFuncArray[i](valOne, valTwo);
43:    printVals(valOne, valTwo);
44:  }
45:  return 0;
46: }
47:
48: void printVals(int x, int y)
49: {
50:   std::cout << "x: " << x << " y: " << y << "\n";
51: }
52:
53: void square(int &x, int &y)
54: {
55:   x *= x;
56:   y *= y;
57: }
58:
59: void cube(int &x, int &y)
```