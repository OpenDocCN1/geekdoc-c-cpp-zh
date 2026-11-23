
## String Functions

| Function Declaration | Description | Header File |
|---|---|---|
| `int atoi(const char[]);` | Converts a string of characters to an integer. | cstdlib |
| `long atol(const char[]);` | Converts a string of characters to a long integer. | cstdlib |
| `double atof(const char a[]);` | Converts a string of characters to a double. | cstdlib |
| `strcat(String_Variable, String_Expression);` | Appends the value of the String_Expression to the end of the string in the String_Variable. | cstring |
| `strcmp(String_Exp1, String_Exp2)` | Returns true if the values of the two string expressions are different; otherwise, returns false. | cstring |
| `strcpy(String_Variable, String_Expression);` | Changes the value of the String_Variable to the value of the String_Expression. | cstring |
| `strlen(String_Expression)` | Returns the length of the String_Expression. | cstring |
| `strncat(String_Variable, String_Expression, Limit);` | Same as strcat except that at most Limit characters are appended. | cstring |
| `strncmp(String_Exp1, String_Exp2, Limit)` | Same as strcmp except that at most Limit characters are compared. | cstring |
| `strncpy(String_Variable, String_Expression, Limit);` | Same as strcpy except that at most Limit characters are copied. | cstring |
| `strstr(String_Expression, Pattern)` | Returns a pointer to the first occurrence of the string Pattern in String_Expression. Returns the NULL pointer if the Pattern is not found. | cstring |
| `strchr(String_Expression, Character)` | Returns a pointer to the first occurrence of the Character in String_Expression. Returns the NULL pointer if Character is not found. | cstring |
| `strrchr(String_Expression, Character)` | Returns a pointer to the last occurrence of the Character in String_Expression. Returns the NULL pointer if Character is not found. | cstring |

1 Some implementations place it in cmath.
2 Returns an integer that is less than zero, zero, or greater than zero according to whether String_Exp1 is less than, equal to, or greater than String_Exp2, respectively. The ordering is lexicographic ordering.

## Random Number Generator

| Function Declaration | Description | Header File |
|---|---|---|
| `int random(int);` | The call random(n) returns a pseudorandom integer greater than or equal to 0 and less than or equal to n-1. (Not available in all implementations. If not available, then you must use rand.) | cstdlib |
| `int rand();` | The call rand() returns a pseudorandom integer greater than or equal to 0 and less than or equal to RAND_MAX. RAND_MAX is a predefined integer constant that is defined in cstdlib. The value of RAND_MAX is implementation dependent but will be at least 32767. | cstdlib |
| `void srand(unsigned int);` | Reinitializes the random number generator. The argument is the seed. Calling srand multiple times with the same argument will cause rand or random (whichever you use) to produce the same sequence of pseudorandom numbers. If rand or random is called without any previous call to srand, the sequence of numbers produced is the same as if there had been a call to srand with an argument of 1. | cstdlib |

## Trigonometric Functions

These functions use radians, not degrees.

| Function Declaration | Description | Header File |
|---|---|---|
| `double acos(double);` | Arc cosine | cmath |
| `double asin(double);` | Arc sine | cmath |
| `double atan(double);` | Arc tangent | cmath |
| `double cos(double);` | Cosine | cmath |
| `double cosh(double);` | Hyperbolic cosine | cmath |
| `double sin(double);` | Sine | cmath |
| `double sinh(double);` | Hyperbolic sine | cmath |
| `double tan(double);` | Tangent | cmath |
| `double tanh(double);` | Hyperbolic tangent | cmath |

## Inline Functions

When a member function definition is short, you can give the function definition within the definition of the class. You simply replace the member function declaration with the member function definition; however, since the definition is within the class definition, you do not include the class name and scope resolution operator. For example, the class Pair defined below has inline function definitions for its two constructors and for the member function get_first:

```
class Pair
{
public:
    Pair() {}
    Pair(char first_value, char second_value)
        : first(first_value), second(second_value) {}
    char get_first()
    {
        return first;
    }
    ...
private:
    char first;
    char second;
};
```

Note that there is no semicolon needed after the closing brace in an inline function definition, though it is not incorrect to have a semicolon there.

Inline function definitions are treated differently by the compiler and so they usually run more efficiently, although they consume more storage. With an inline function, each function call in your program is replaced by a compiled version of the function definition, so calls to inline functions do not have the overhead of a normal function call.

## Overloading the Array Index Square Brackets

You can overload the square brackets, [], for a class so that they can be used with objects of the class. If you want to use [] in an expression on the left-hand side of an assignment operator, then the operator must be defined to return a reference, which is indicated by adding & to the returned type. (This has some similarity to what we discussed for overloading the I/O operators << and >>.) When overloading [], the operator [] must be a member function; the overloaded [] cannot be a friend operator. (In this regard, [] is overloaded in a way similar to the way in which the assignment operator = is overloaded; overloading = is discussed in the section of Chapter 11 entitled “Overloading the Assignment Operator.”)

For example, the following defines a class called Pair whose objects behave like arrays of characters with the two indexes 1 and 2 (not 0 and 1):

```
class Pair
{
public:
    Pair();
    Pair(char first_value, char second_value);
    char& operator[](int index);
private:
    char first;
    char second;
};
```

The definition of the member function[] can be as follows:

```
char& Pair::operator[](int index)
{
    if (index == 1)
        return first;
    else if (index == 2)
        return second;
    else
    {
        cout << "Illegal index value.\n";
        exit(1);
    }
}
```

Objects are declared and used as follows:

```
Pair a;
a[1] = 'A';
a[2] = 'B';
cout << a[1] << a[2] << endl;
```

Note that in a[1], a is the calling object and 1 is the argument to the member function [].

When defining member functions for a class, you sometimes want to refer to the calling object. The `this` pointer is a predefined pointer that points to the calling object. For example, consider a class like the following:

```
class Sample
{
public:
    ...
    void show_stuff();
    ...
private:
    int stuff;
    ...
};
```

The following two ways of defining the member function show_stuff are equivalent:

```
void Sample::show_stuff()
{
    cout << stuff;
}
//Not good style, but this illustrates the this pointer:
void Sample::show_stuff()
{
    cout << (this->stuff);
}
```

Notice that `this` is not the name of the calling object, but is the name of a pointer that points to the calling object. The `this` pointer cannot have its value changed; it always points to the calling object.

As the comment before the previous sample use of `this` indicates, you normally have no need for the pointer `this`. However, in a few situations it is handy.

One place where the `this` pointer is commonly used is in overloading the assignment operator =. For example, consider the following class:

### Overloading the assignment operator

```
class StringClass
{
public:
...
StringClass& operator =(const StringClass& right_side);
...
private:
char *a;//Dynamic array for a string value ended with '\0.'
};
```

The following definition of the overloaded assignment operator can be used in chains of assignments like

```
s1 = s2 = s3;
```

This chain of assignments means

```
s1 = (s2 = s3);
```

The definition of the overloaded assignment operator uses the `this` pointer to return the object on the left side of the = sign (which is the calling object):

```
//This version does not work in all cases. Also see the next version.
StringClass& StringClass::operator =(const StringClass& right_side)
{
delete [] a;
a = new char[strlen(right_side.a) + 1];
strcpy(a, right_side.a);
return *this;
}
```

The definition above does have a problem in one case: If the same object occurs on both sides of the assignment operator (like s = s;), then the array member will be deleted. To avoid this problem, you can use the `this` pointer to test this special case as follows:

```
//Final version with bug fixed:
StringClass& StringClass::operator =(
const StringClass& right_side)
{
if (this == &right_side)
{
return *this;
}
else
{
delete [] a;
a = new char[strlen(right_side.a) + 1];
strcpy(a, right_side.a);
return *this;
}
}
