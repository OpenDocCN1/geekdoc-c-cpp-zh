# LISTING 14.2 Continued

```
else
{
    printWidth = aWidth;
    printHeight = aHeight;
}
for (int i = 0; i < printHeight; i++)
{
    for (int j = 0; j < printWidth; j++)
    {
        std::cout << "*";
    }
    std::cout << "\n";
}
int main()
{
    Rectangle box(20, 5);
    std::cout << "drawShape(0, 0, true)...\n";
    box.drawShape(0, 0, true);
    std::cout << "drawShape(20, 5)...\n";
    box.drawShape(20, 5);
    return 0;
}
```

This program produces the following output:

```
drawShape(0, 0, true)...
**************************************************
**************************************************
**************************************************
**************************************************
**************************************************
drawShape(20, 5)...
**************************************************
**************************************************
**************************************************
**************************************************
**************************************************
```

Listing 14.2 replaces the overloaded drawShape() function with a single function that has default parameters. The function is declared on lines 8–9 to take three parameters. The first two, aWidth and aHeight, are integers. The third, useCurrentValue, is a bool (true or false) that defaults to false.

The implementation of this function begins on line 20. The third parameter, useCurrentValue, is evaluated. If it is true, the member variables width and height are used to set the local variables printWidth and printHeight.

If useCurrentValue is false, either because it defaulted to false or was set by the user to that value, the first two parameters are used to set printWidth and printHeight.