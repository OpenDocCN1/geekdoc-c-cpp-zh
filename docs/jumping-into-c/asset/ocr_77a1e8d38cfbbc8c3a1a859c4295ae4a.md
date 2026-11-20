accident, changing the behavior of code that assumed the variable had the same value that it started with.

For example, if you have some code that prompts a user for a first and last name, and then creates a new string that contains the user's full name, you would make that full name variable const since it shouldn't change.

# Const propagation

Const is viral. Once you have declared a variable as const, it cannot be passed by reference into a method that takes a non-const reference, and it can't be passed by pointer to a method that takes a non-const pointer since that method might try to modify the value via the pointer. A const X* is a different type than an X* and a const X& (declaring a reference to an x) is a different type than a X&. You can convert an X* to a const X* or an X& to a const X&, but you can't go the other way. For example, if you write a method like this, it will not compile:

```
void print_nonconst_val (int& p_val)
{
    cout << p_val;
}

const int x = 10;

print_nonconst_val( x ); // will not compile, cannot pass a const int to a
function taking a non-const reference
```

This restriction only applies to reference and pointers, where the original value is being shared. If the variable is copied, such as when passing by value, you don't need to make the function parameter const:

```
void print_nonconst_val (int val)
{
    cout << val;
}

const int x = 10;

print_nonconst_val( x ); // fine, x is copied, so it doesn't matter that val
// isn't const since it's local to the print_nonconst_val function
```

As a result, as soon as you make one variable const, you may find that you need to make other variables const—especially pointer and reference function parameters.

Using const can be tricky if you are working with a library or a set of helper methods that do not use const-ness anywhere. On the other hand, if you are building a library or your own helper methods, you should use const, so that the code that uses your methods can also take advantage of const-ness.

The C++ standard library is built with const-ness in mind, so that you can safely use const variables in your own code and use those variables with the standard library.

Throughout the rest of the book, I will use const variables when appropriate.