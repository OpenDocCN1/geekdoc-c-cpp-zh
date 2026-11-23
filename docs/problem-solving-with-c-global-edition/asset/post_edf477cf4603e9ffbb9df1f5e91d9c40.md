
## DISPLAY 8.9 Using a Vector

```
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> v;
    cout << "Enter a list of positive numbers.\n"
         << "Place a negative number at the end.\n";
    int next;
    cin >> next;
    while (next > 0)
    {
        v.push_back(next);
        cout << next << " added. ";
        cout << "v.size() = " << v.size() << endl;
        cin >> next;
    }

    cout << "You entered:\n";
    for (unsigned int i = 0; i < v.size(); i++)
        cout << v[i] << " ";
    cout << endl;

    return 0;
}
```

## Sample Dialogue

> Enter a list of positive numbers.
> Place a negative number at the end.
> 2 4 6 8 -1
> 2 added. v.size() = 1
> 4 added. v.size() = 2
> 6 added. v.size() = 3
> 8 added. v.size() = 4
> You entered:
> 2 4 6 8

To set the ith element, for i greater than or equal to 10, you would use push_back.

When you use the constructor with an integer argument, vectors of numbers are initialized to the zero of the number type. If the vector base type is a class type, the default constructor is used for initialization.

The vector definition is given in the library vector, which places it in the std namespace. Thus, a file that uses vectors would include the following (or something similar):

```
#include <vector>
using namespace std;
```

## PITFALL Using Square Brackets Beyond the Vector Size

If v is a vector and i is greater than or equal to v.size(), then the element v[i] does not yet exist and needs to be created by using push_back to add elements up to and including position i. If you try to set v[i] for i greater than or equal to v.size(), as in

```
v[i] = n;
```

then you may or may not get an error message, but your program will undoubtedly misbehave at some point.

## Vectors

Vectors are used very much like arrays are used, but a vector does not have a fixed size. If it needs more capacity to store another element, its capacity is automatically increased. Vectors are defined in the library <vector>, which places them in the std namespace. Thus, a file that uses vectors would include the following (or something similar):

```
#include <vector>
using namespace std;
```

The vector class for a given Base_Type is written vector <Base_Type>. Two sample vector declarations are

```
vector<int> v; //default constructor
//producing an empty vector.
vector<AClass> record(20); //vector constructor
//for AClass to initialize 20
elements.
```

Elements are added to a vector using the member function push_back, as illustrated below:

```
v.push_back(42);
```

Once an element position has received its first element, either with push_back or with a constructor initialization, that element position can then be accessed using square bracket notation, just like an array element.

## PROGRAMMING TIP Vector Assignment Is Well Behaved

The assignment operator with vectors does an element-by-element assignment to the vector on the left-hand side of the assignment operator (increasing capacity if needed and resetting the size of the vector on the left-hand side of the assignment operator). Thus, provided the assignment operator on the base type makes an independent copy of the element of the base type, then the assignment operator on the vector will make an independent copy.

Note that for the assignment operator to produce a totally independent copy of the vector on the right-hand side of the assignment operator requires that the assignment operator on the base type make completely independent copies. The assignment operator on a vector is only as good (or bad) as the assignment operator on its base type. (Details on overloading the assignment operator for classes that need it are given in Chapter 11.)

## Efficiency Issues

At any point in time a vector has a capacity, which is the number of elements for which it currently has memory allocated. The member function capacity() can be used to find out the capacity of a vector. Do not confuse the capacity of a vector with the size of a vector. The size is the number of elements in a vector, while the capacity is the number of elements for which there is memory allocated. Typically, the capacity is larger than the size, and the capacity is always greater than or equal to the size.

Whenever a vector runs out of capacity and needs room for an additional member, the capacity is automatically increased. The exact amount of the increase is implementation-dependent but always allows for more capacity than is immediately needed. A commonly used implementation scheme is for the capacity to double whenever it needs to increase. Since increasing capacity is a complex task, this approach of reallocating capacity in large chunks is more efficient than allocating numerous small chunks.

> **Size and Capacity**
> 
> The size of a vector is the number of elements in the vector. The capacity of a vector is the number of elements for which it currently has memory allocated. For a vector v, the size and capacity can be recovered with the member functions v.size() and v.capacity().

You can completely ignore the capacity of a vector and that will have no effect on what your program does. However, if efficiency is an issue, you might want to manage capacity yourself and not simply accept the default behavior of doubling capacity whenever more is needed. You can use the member function reserve to explicitly increase the capacity of a vector. For example,

```
v.reserve(32);
```

sets the capacity to at least 32 elements, and

```
v.reserve(v.size() + 10);
```

sets the capacity to at least 10 more than the number of elements currently in the vector. Note that you can rely on v.reserve to increase the capacity of a vector, but it does not necessarily decrease the capacity of a vector if the argument is smaller than the current capacity.

You can change the size of a vector using the member function resize. For example, the following resizes a vector to 24 elements:

```
v.resize(24);
```

If the previous size was less than 24, then the new elements are initialized as we described for the constructor with an integer argument. If the previous size was greater than 24, then all but the first 24 elements are lost. The capacity is automatically increased if need be. Using resize and reserve, you can shrink the size and capacity of a vector when there is no longer any need for some elements or some capacity.

## SELF-TEST EXERCISES

19. Is the following program legal? If so, what is the output?

```
#include <iostream>
#include <vector>
using namespace std;
int main()
{
    vector<int> v(10);
    int i;
    for (i = 0; i < v.size(); i++)
        v[i] = 1;
    vector<int> copy;
    copy = v;
    v[0] = 42;
    for (i = 0; i < copy.size(); i++)
        cout << copy[i] << " ";
    cout << endl;
    return 0;
}
```

20. What is the difference between the size and the capacity of a vector?

## CHAPTER SUMMARY

- A C-string variable is the same thing as an array of characters, but it is used in a slightly different way. A string variable uses the null character '\0' to mark the end of the string stored in the array.

- C-string variables usually must be treated like arrays, rather than simple variables of the kind we used for numbers and single characters. In particular, you cannot assign a C-string value to a C-string variable using the equal sign, =, and you cannot compare the values in two C-string variables using the == operator. Instead, you must use special C-string functions to perform these tasks.

- The ANSI/ISO standard <string> library provides a fully featured class called string that can be used to represent strings of characters.

- Objects of the class string are better behaved than C strings. In particular, the assignment and equal operators, = and ==, have their intuitive meaning when used with objects of the class string.

- Vectors can be thought of as arrays that can grow (and shrink) in length while your program is running.

## Answers to Self-Test Exercises

- 1. The following two are equivalent to each other (but not equivalent to any others):
`char string_var[10] = "Hello";`
`char string_var[10] = {'H', 'e', 'l', 'l', 'o', '\0'};`

- The following two are equivalent to each other (but not equivalent to any others):
`char string_var[6] = "Hello";`
`char string_var[] = "Hello";`

- The following is not equivalent to any of the others:
`char string_var[10] = {'H', 'e', 'l', 'l', 'o'};`

- 2. "DoBeDo to you"

- 3. The declaration means that string_var has room for only six characters (including the null character '\0'). The function strcat does not check that there is room to add more characters to string_var, so strcat will write all the characters in the string "and Good-Bye." into memory, even though that requires more memory than has been assigned to string_var. This means that memory that should not be changed will be changed. The net effect is unpredictable, but bad.
