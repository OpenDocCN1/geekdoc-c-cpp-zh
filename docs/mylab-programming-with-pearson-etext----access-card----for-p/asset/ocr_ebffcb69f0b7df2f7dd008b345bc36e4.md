```
FUNCTION DECLARATIONS
class Class_Name
{
   public:
      . . .
      friend istream& operator >>(istream& Parameter_1,
                                         Class_Name& Parameter_2);
      friend ostream& operator <<(ostream& Parameter_3,
                                         const Class_Name&
                                         Parameter_4);
      . . .
DEFINITIONS
istream& operator >>(istream& Parameter_1,
                         Class_Name& Parameter_2)
{
   . . .
}
ostream& operator <<(ostream& Parameter_3,
                         const Class_Name& Parameter_4)
{
   . . .
}
```

# DISPLAY 11.8 Overloading << and >> (part 1 of 4)

```
1 //Program to demonstrate the class Money
2 #include <iostream>
3 #include <fstream>
4 #include <cstdlib>
5 #include <cctype>
6 using namespace std;
7
8 //Class for amounts of money in U.S. currency.
9 class Money
10 {
11    public:
12       friend Money operator +(const Money& amount1,
13                                const Money& amount2);
14       friend Money operator -(const Money& amount);
```

This is an improved version
of the class Money that
we gave in Display 11.6.

Although we have omitted
some of the comments from
Displays 11.5 and 11.6,
you should include them.