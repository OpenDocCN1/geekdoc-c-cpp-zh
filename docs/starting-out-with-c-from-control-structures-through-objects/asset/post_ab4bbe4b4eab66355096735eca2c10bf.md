
Town t = { "Canton", "Haywood", 9478 };

- A) What value is stored in t.townName?
- B) What value is stored in t.countyName?
- C) What value is stored in t.population?
- D) What value is stored in t.elevation?

### 8. Look at the following code.

```cpp
struct Rectangle
{
   int length;
   int width;
};
```

```cpp
Rectangle *r;
```

Write statements that

- A) Dynamically allocate a Rectangle structure variable and use r to point to it.
- B) Assign 10 to the structure's length member and 14 to the structure's width member.

### 9. What is the difference between a union and a structure?

### 10. Look at the following code.

```cpp
union Values
{
   int ivalue;
   double dvalue;
};
```

```cpp
Values v;
```

Assuming that an int uses four bytes and a double uses eight bytes, how much memory does the variable v use?

### 11. What will the following code display?

```cpp
enum { POODLE, BOXER, TERRIER };
cout << POODLE << " " << BOXER << " " << TERRIER << endl;
```

### 12. Look at the following declaration.

```cpp
enum Person { BILL, JOHN, CLAIRE, BOB };
Person p;
```

Indicate whether each of the following statements or expressions is valid or invalid.

- A) p = BOB;
- B) p++;
- C) BILL > BOB
- D) p = 0;
- E) int x = BILL;
- F) p = static_cast<Person>(3);
- G) cout << CLAIRE << endl;

## Fill-in-the-Blank

13. Before a structure variable can be created, the structure must be ______.
14. The ______ is the name of the structure type.
15. The variables declared inside a structure declaration are called ______.
16. A(n) ______ is required after the closing brace of a structure declaration.
17. In the definition of a structure variable, the ______ is placed before the variable name, just like the data type of a regular variable is placed before its name.
18. The ______ operator allows you to access structure members.

## Algorithm Workbench

19. The structure Car is declared as follows:
```cpp
struct Car
{
   string carMake;
   string carModel;
   int yearModel;
   double cost;
};
```
Write a definition statement that defines a Car structure variable initialized with the following data:
Make: Ford
Model: Mustang
Year Model: 1968
Cost: $20,000

20. Define an array of 25 of the Car structure variables (the structure is declared in Question 19).

21. Define an array of 35 of the Car structure variables. Initialize the first three elements with the following data:

| Make | Model | Year | Cost |
|------|-------|------|------|
| Ford | Taurus | 1997 | $21,000 |
| Honda | Accord | 1992 | $11,000 |
| Lamborghini | Countach | 1997 | $200,000 |

22. Write a loop that will step through the array you defined in Question 21, displaying the contents of each element.

23. Declare a structure named tempScale, with the following members:
fahrenheit: a double
centigrade: a double
Next, declare a structure named Reading, with the following members:
windSpeed: an int
humidity: a double
temperature: a TempScale structure variable
Next define a Reading structure variable.

24. Write statements that will store the following data in the variable you defined in Question 23.
Wind Speed: 37 mph
Humidity: 32%
Fahrenheit temperature: 32 degrees
Centigrade temperature: 0 degrees

25. Write a function called showReading. It should accept a Reading structure variable (see Question 23) as its argument. The function should display the contents of the variable on the screen.

26. Write a function called findReading. It should use a Reading structure reference variable (see Question 23) as its parameter. The function should ask the user to enter values for each member of the structure.

27. Write a function called getReading, which returns a Reading structure (see Question 23). The function should ask the user to enter values for each member of a Reading structure, then return the structure.

28. Write a function called recordReading. It should use a Reading structure pointer variable (see Question 23) as its parameter. The function should ask the user to enter values for each member of the structure pointed to by the parameter.

29. Rewrite the following statement using the structure pointer operator:
(*rptr).windSpeed = 50;

30. Rewrite the following statement using the structure pointer operator:
(*strPtr).num = 10;

31. Write the declaration of a union called Items with the following members:
- alpha: a character
- num: an integer
- bigNum: a long integer
- real: a float

Next, write the definition of an Items union variable.

32. Write the declaration of an anonymous union with the same members as the union you declared in Question 31.

33. Write a statement that stores the number 452 in the num member of the anonymous union you declared in Question 32.

34. Look at the following statement.
enum Color { RED, ORANGE, GREEN, BLUE };

A) What is the name of the data type declared by this statement?
B) What are the enumerators for this type?
C) Write a statement that defines a variable of this type and initializes it with a valid value.

35. A pet store sells dogs, cats, birds, and hamsters. Write a declaration for an anonymous enumerated data type that can represent the types of pets the store sells.

## True or False

- 36. T F A semicolon is required after the closing brace of a structure or union declaration.
- 37. T F A structure declaration does not define a variable.
- 38. T F The contents of a structure variable can be displayed by passing the structure variable to the cout object.
- 39. T F Structure variables may not be initialized.
- 40. T F In a structure variable's initialization list, you do not have to provide initializers for all the members.
- 41. T F You may skip members in a structure's initialization list.
- 42. T F The following expression refers to the element 5 in the array carInfo: carInfo.model[5]
- 43. T F An array of structures may be initialized.
- 44. T F A structure variable may not be a member of another structure.
- 45. T F A structure member variable may be passed to a function as an argument.
- 46. T F An entire structure may not be passed to a function as an argument.
- 47. T F A function may return a structure.
- 48. T F When a function returns a structure, it is always necessary for the function to have a local structure variable to hold the member values that are to be returned.
- 49. T F The indirection operator has higher precedence than the dot operator.
- 50. T F The structure pointer operator does not automatically dereference the structure pointer on its left.
- 51. T F In a union, all the members are stored in different memory locations.
- 52. T F All the members of a union may be used simultaneously.
- 53. T F You may define arrays of unions.
- 54. T F You may not define pointers to unions.
- 55. T F An anonymous union has no name.
- 56. T F If an anonymous union is defined globally (outside all functions), it must be declared static.

## Find the Errors

Each of the following declarations, programs, and program segments has errors. Locate as many as you can.

```cpp
57. struct
{
    int x;
    float y;
};
```

```cpp
58. struct Values
{
    string name;
    int age;
}
```

```cpp
59. struct TwoVals
{
    int a, b;
};
int main()
{
    TwoVals.a = 10;
    TwoVals.b = 20;
    return 0;
}
```

```cpp
60. #include <iostream>
using namespace std;
struct ThreeVals
{
    int a, b, c;
};
int main()
{
    ThreeVals vals = {1, 2, 3};
    cout << vals << endl;
    return 0;
}
```

```cpp
61. #include <iostream>
#include <string>
using namespace std;
struct names
{
    string first;
    string last;
};
int main()
{
    names customer = "Smith", "Orley";
    cout << names.first << endl;
    cout << names.last << endl;
    return 0;
}
```

```cpp
62. struct FourVals
{
    int a, b, c, d;
};
int main()
{
    FourVals nums = {1, 2, , 4};
    return 0;
}
```

```cpp
63. #include <iostream>
using namespace std;

struct TwoVals
{
    int a = 5;
    int b = 10;
};
int main()
{
    TwoVals v;
    cout << v.a << " " << v.b;
    return 0;
}
```

```cpp
64. struct TwoVals
{
    int a = 5;
    int b = 10;
};

int main()
{
    TwoVals varray[10];
    varray.a[0] = 1;
    return 0;
}
```

```cpp
65. struct TwoVals
{
    int a;
    int b;
};
TwoVals getVals()
{
    TwoVals.a = TwoVals.b = 0;
}
```

```cpp
66. struct ThreeVals
{
    int a, b, c;
};

int main ()
{
    TwoVals s, *sptr;
    sptr = &s;
    *sptr.a = 1;
    return 0;
}
```

```cpp
67. #include <iostream>
using namespace std;

union Compound
{
    int x;
    float y;
};
```
