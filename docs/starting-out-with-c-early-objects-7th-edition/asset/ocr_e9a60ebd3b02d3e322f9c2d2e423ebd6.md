exist yet. For example, the following declaration is illegal:

```
```cpp
// Illegal structure declaration
struct
{
    int day = 25,
    month = 9,
    year = 1998;
};
```
```

Because a structure declaration only declares what a structure “looks like,” the member variables are not created in memory until the structure is instantiated by defining a variable of that structure type. And then there is no place to store an initial value.

Although an initialization list is easy to use, it has two drawbacks:

+   1. It does not allow you to leave some members uninitialized and still initialize others that follow.
+   2. It will not work on many compilers if the structure includes any objects, such as strings.

In these cases you can initialize structure member variables the same way you initialize class variables—by using a constructor. As with a class constructor, a constructor for a structure must be a public member function with the same name as the structure and no return type. Because all structure members are public by default, however, the keyword public does not have to be used. Here is a structure declaration for a structure named Employee that includes a 2-argument constructor that provides default values in case an Employee variable is created without passing any arguments to the constructor.

```
```cpp
struct Employee
{
    string name;        // Employee name
    int vacationDays;   // Vacation days
```
```