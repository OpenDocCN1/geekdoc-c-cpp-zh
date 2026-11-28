+   2.12 A) short or unsigned short
+       B) int
+       C) They both use the same amount of memory.
+   2.13 unsigned short, unsigned int, and unsigned long
+   2.14 int apples = 20;
+   2.15 int xCoord = 2, yCoord = -4, zCoord = 6;
+   2.16 6.31E17
+   2.17 3

```
2.18 #include <iostream>
using namespace std;
int main()
{
int age;
double weight;
age = 26;
weight = 168.5;
cout << "My age is " << age << " and my weight is ";
cout << weight << " pounds.\n";
return 0;
}
```

+   2.19 67, 70, 87
+   2.20 'B'
+   2.21 1 byte, 2 bytes, 6 bytes, 1 byte
+   2.22 The string literal "Z" is being stored in the character variable letter.
+   2.23 string

```
2.24 // Substitute your name, address, and phone
// number for those shown in this program.
#include <iostream>
#include <string>
using namespace std;
int main()
{
string name, address, phone;
name = "George Davis";
address = "179 Ravenwood Lane";
phone = "555-6767";
cout << name << endl;
cout << address << endl;
cout << phone << endl;
return 0;
}
```

2.25 Invalid. The value on the left of the = operator must be an lvalue, such as a variable name.