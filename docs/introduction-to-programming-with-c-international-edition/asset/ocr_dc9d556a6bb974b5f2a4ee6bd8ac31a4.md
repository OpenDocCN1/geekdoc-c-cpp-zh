```
int count = 5;
short status = 2;
char letter = 'A';
string s = "ABC";
int* pCount = &count;
short* pStatus = &status;
char* pLetter = &letter;
string* pString = &s;
pCount = &count;
// address operator
// &count means the address of count
*: dereferencing operator
*pCount means the value pointed by pCount is assigned to v.
```

![](bbox=[0.24, 0.08, 0.65, 0.72])

# FIGURE 11.1 pCount contains the memory address of variable count.

Listing 11.1 gives a complete example that demonstrates the use of pointers.

# LISTING 11.1 TestPointer.cpp

```
1 #include <iostream>
2 #include <string>
3
4 int main()
5 {
6   int count = 5;          // declare variable
7   int* pCount = &count;   // declare pointer
```