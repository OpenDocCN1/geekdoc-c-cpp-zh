# Structure Data Type

The structure data type in C++ is used to define a custom data type that can hold multiple values of different data types. Structures are declared using the struct keyword.

Example:

```
struct Person {
string name;
int age;
};
Person person1 = {"John Doe", 30};
```

In the above given sample program, a structure called Person is defined with two member variables: name (a string) and age (an integer). An instance of the structure called person1 is declared and initialized with a name and an age.

# Union Data Type

The union data type in C++ is used to define a custom data type that can hold one value of several different data types. Unions are declared using the union keyword.

Example:

```
union Number {
int i;
float f;
};
Number number1;
number1.i = 42;
```

In the above given sample program, a union called Number is defined with two member variables: i (an integer) and f (a float). An instance of the union called number1 is declared and assigned an integer value.