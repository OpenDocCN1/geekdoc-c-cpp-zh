```
{
int x = 123;
int y = 456;
std::cout << "The values with automatic storage durations are: " << x
<< " and " << y;
}
```

# 22.2 Dynamic Storage Duration

Write a program which defines a variable of type int* which points to an object with dynamic storage duration (placed on the heap):

```
#include <iostream>

int main()
{
    int* p = new int{ 123 };
    std::cout << "The value with a dynamic storage duration is: " << *p;
    delete p;
}
```

# CHAPTER 22 EXERCISES

# Explanation

In this example, the object p only points at the object with dynamic storage duration. The p object itself has an automatic storage duration. To delete the object on the heap, we need to use the delete operator.

# 22.3 Automatic and Dynamic Storage Durations

Write a program that defines a variable of type int called x, automatic storage duration, and a variable of type int* which points to an object with dynamic storage duration. Both variables are in the same scope:

```
#include <iostream>

int main()
{
```