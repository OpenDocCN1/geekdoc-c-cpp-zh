# LISTING 20.6 Continued

```
23:     case 1:
24:         pFuncArray[i] = getVals;
25:         break;
26:     case 2:
27:         pFuncArray[i] = square;
28:         break;
29:     case 3:
30:         pFuncArray[i] = cube;
31:         break;
32:     case 4:
33:         pFuncArray[i] = swap;
34:         break;
35:     default:
36:         pFuncArray[i] = 0;
37:     }
38: }
39:
40:     for (i = 0; i < maxArray; i++)
41:     {
42:         pFuncArray[i](valOne, valTwo);
43:         printVals(valOne, valTwo);
44:     }
45:     return 0;
46: }
47:
48: void printVals(int x, int y)
49: {
50:     std::cout << "x: " << x << " y: " << y << " \n";
51: }
52:
53: void square(int &x, int &y)
54: {
55:     x *= x;
56:     y *= y;
57: }
58:
59: void cube(int &x, int &y)
60: {
61:     int tmp;
62:     tmp = x;
63:     x *= x;
64:     x *= tmp;
65:     tmp = y;
66:     y *= y;
67:     y *= y;
68:     y *= y + tmp;
69: }
70:
71: void swap(int &x, int &y)
72: {
73:     int temp;
74:     temp = x;
75:     x = y;
76:     y = temp;
77: }
78:
79: void getVals(int &valOne, int &valTwo)
80: 
```