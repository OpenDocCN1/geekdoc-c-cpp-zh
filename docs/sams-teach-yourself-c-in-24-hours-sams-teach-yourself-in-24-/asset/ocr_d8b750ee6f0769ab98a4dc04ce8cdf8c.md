# LISTING 14.2 Continued

```
34: else
35: {
36: printWidth = aWidth;
37: printHeight = aHeight;
38: }
39: }
40: for (int i = 0; i < printHeight; i++)
41: {
42: for (int j = 0; j < printWidth; j++)
43: {
44: std::cout << "*";
45: }
46: std::cout << "\n";
47: }
48: }
49:
50: int main()
51: {
52: Rectangle box(20, 5);
53: std::cout << "drawShape(0, 0, true)...\n";
54: box.drawShape(0, 0, true);
55: std::cout << "<drawShape(25, 4)...\n";
56: box.drawShape(25, 4);
57: return 0;
58: }
```

This program produces the following output:

```
drawShape(0, 0, true)...
****************************************
****************************************
****************************************
****************************************
****************************************
****************************************
****************************************
****************************************
drawShape(25, 4)...
****************************************
****************************************
****************************************
****************************************
****************************************
```

Listing 14.2 replaces the overloaded drawShape() function with a single function that has default parameters. The function is declared on lines 8-9 to take three parameters. The first two, aWidth and aHeight, are integers. The third, useCurrentValue, is a bool (true or false) that defaults to false.

The implementation for this function begins on line 20. The third parameter, useCurrentValue, is evaluated. If it is true, the member variables width and height are used to set the local variables printWidth and printHeight.

If useCurrentValue is false, either because it defaulted to false or was set by the user to that value, the first two parameters are used to set printWidth and printHeight.