
### Contents of intarray.cpp

```
1 #include "intarray.h"
2 #include <cstddef>
3 //
4 // ****************************************************************
5 // Constructor for IntArray class. Sets the size of *
6 // the array and allocates memory for it. *
7 // ****************************************************************
8 IntArray::IntArray(int s)
9 {
10 arraySize = s;
11 aptr = new int [s];
12 for (int count = 0; count < arraySize; count++)
13 *(aptr + count) = 0;
14 }
15
16 // ****************************************************************
17 // Copy constructor for IntArray class. *
18 // ****************************************************************
19 IntArray::IntArray(const IntArray &obj)
20 {
21 arraySize = obj.arraySize;
22 aptr = new int [arraySize];
23 for(int count = 0; count < arraySize; count++)
24 *(aptr + count) = *(obj.aptr + count);
25 }
26
27 // ****************************************************************
28 // Destructor for IntArray class. *
29 // ****************************************************************
30 IntArray::~IntArray()
31 {
32 if (arraySize > 0)
33 delete [] aptr;
34 }
35
36 // ****************************************************************
37 // subError function. Displays an error message and *
38 // exits the program when a subscript is out of range. *
39 // ****************************************************************
40 void IntArray::subError() const
41 {
42 cout << "ERROR: Subscript out of range.\n";
43 exit(0);
44 }
45
46 // ****************************************************************
47 // Overloaded [] operator. The argument is a subscript *
48 // This function returns a reference to the element *
49 // in the array indexed by the subscript. *
50 int &IntArray::operator[](int sub) const
51 {
52     if (sub < 0 || sub >= arraySize)
53         subError();
54     return aptr[sub];
55 }
```

Program 11-13 demonstrates how the class works.

### Program 11-13

```
1 // This program demonstrates a class that behaves
2 // like an array.
3 #include <iostream>
4 #include "IntArray.h"
5 using namespace std;
6
7 int main()
8 {
9    IntArray table(10);
10
11   // Store values in the array
12   for (int x = 0; x < table.size(); x++)
13      table[x] = (x * 2);
14
15   // Display the values in the array
16   for (int x = 0; x < table.size(); x++)
17      cout << table[x] << " ";
18   cout << endl;
19
20   // Use the built-in + operator on array elements
21   for (int x = 0; x < table.size(); x++)
22      table[x] = table[x] + 5;
23
24   // Display the values in the array
25   for (int x = 0; x < table.size(); x++)
26      cout << table[x] << " ";
27   cout << endl;
28
29   // Use the built-in ++ operator on array elements
30   for (int x = 0; x < table.size(); x++)
31      table[x]++;
32
33   // Display the values in the array
34   for (int x = 0; x < table.size(); x++)
35      cout << table[x] << " ";
36   cout << endl;
37
38   return 0;
39 }
```

### Program Output

```
0 2 4 6 8 10 12 14 16 18
5 7 9 11 13 15 17 19 21 23
6 8 10 12 14 16 18 20 22 24
```

Program 11-14 demonstrates the IntArray class's bounds-checking capability.

### Program 11-14

```
1 // This program demonstrates the bounds-checking
2 // capabilities of the IntArray class.
3 #include <iostream>
4 #include "IntArray.h"
5 using namespace std;
6
7 int main()
8 {
9 IntArray table(10);
10
11 // Store values in the array
12 for (int x = 0; x < table.size(); x++)
13 table[x] = x;
14
15 // Display the values in the array
16 for (int x = 0; x < table.size(); x++)
17 cout << table[x] << " ";
18 cout << endl;
19
20 cout << "Attempting to store outside the array bounds:\n";
21 table[table.size()] = 0;
22
23 return 0;
24 }
```

### Program Output

0 1 2 3 4 5 6 7 8 9
Attempting to store outside the array bounds:
ERROR: Subscript out of range.

### Checkpoint

- 11.14 Assume there is a class named Pet. Write the prototype for a member function of Pet that overloads the = operator.

- 11.15 Assume that dog and cat are instances of the Pet class, which has overloaded the = operator. Rewrite the following statement so it appears in function call notation instead of operator notation:
  dog = cat;

- 11.16 What is the disadvantage of an overloaded = operator returning void?

- 11.17 Describe the purpose of the this pointer.

- 11.18 The this pointer is automatically passed to what type of functions?

- 11.19 Assume there is a class named Animal, which overloads the = and + operators. In the following statement, assume cat, tiger, and wildcat are all instances of the Animal class:
  wildcat = cat + tiger;

  Of the three objects, wildcat, cat, and tiger, which is calling the operator+ function? Which object is passed as an argument into the function?

- 11.20 What does the use of a dummy parameter in a unary operator function indicate to the compiler?

- 11.21 Describe the values that should be returned from functions that overload relational operators.

- 11.22 What is the advantage of overloading the << and >> operators?

- 11.23 What type of object should an overloaded << operator function return?

- 11.24 What type of object should an overloaded >> operator function return?

- 11.25 If an overloaded << or >> operator accesses a private member of a class, what must be done in the class's declaration?

- 11.26 Assume the class NumList has overloaded the [] operator. In the expression below, list1 is an instance of the NumList class:
  list1[25]
  Rewrite this expression to explicitly call the function that overloads the [] operator.

- 11.27 When overloading a binary operator such as + or – as an instance member function of a class, what object is passed into the operator function's parameter?

- 11.28 Explain why overloaded prefix and postfix ++ and -- operator functions should return a value.

- 11.29 How does C++ tell the difference between an overloaded prefix and postfix ++ or -- operator function?

- 11.30 Overload the function call operator () (int i, int j) for the IntArray class of Program 11-13 to return the sum of all array entries in positions i through j.

## 11.7 Type Conversion Operators

> CONCEPT: Special operator functions may be written to convert a class object to any other type.

As you’ve already seen, operator functions allow classes to work more like built-in data types. Another capability that operator functions can give classes is automatic type conversion.

Data type conversion happens “behind the scenes” with the built-in data types. For instance, suppose a program uses the following variables:

```
int i;
double d;
```

The following statement automatically converts the value in i to a double and stores it in d:

```
d = i;
```

Likewise, the following statement converts the value in d to an integer (truncating the fractional part) and stores it in i:

```
i = d;
```

The same functionality can also be given to class objects. For example, assuming distance is a Length object and d is a double, the following statement would conveniently store distance into a floating-point number stored in d, if Length is properly written:

```
d = distance;
```

To be able to use a statement such as this, an operator function must be written to perform the conversion. Here is an operator function for converting a Length object to a double:

```
Length::operator double() const
{
    return len_inches / 12 + (len_inches %12) / 12.0;
}
```

This function computes the real decimal equivalent of a length measurement in feet. For example, a measurement of 4 feet 6 inches would be converted to the real number 4.5.

![](img/9245f44394d422ccff065269d9e9978e_773_0.png)

> **NOTE:** No return type is specified in the function header because the return type is inferred from the name of the operator function. Also, because the function is a member function, it operates on the calling object and requires no other parameters.

Program 11-15 demonstrates a modified version of the Length class with both a double and an int conversion operator. The int operator simply returns the number of inches of the Length object.

```
Contents of Length2.h

1 #ifndef _LENGTH1_H
2 #define _LENGTH1_H
3 #include <iostream>
4 using namespace std;
5
6 class Length
7 {
8 private:
9 int len_inches;
10 public:
11 Length(int feet, int inches)
12 {
13 setLength(feet, inches);
14 }
15 Length(int inches) { len_inches = inches; }
16 int getFeet() const { return len_inches / 12; }
17 int getInches() const { return len_inches % 12; }
18 void setLength(int feet, int inches)
19 {
20 len_inches = 12 * feet + inches;
21 }
22 // Type conversion operators
23 operator double() const;
24 operator int() const { return len_inches; }
25
26 // Overloaded stream output operator
27 friend ostream &operator<<(ostream &out, Length a);
28 };
#endif
```
