
non-const reference to a constant. That would mean you could change the value of the constant, 5, which doesn't make sense. unnamedRef2 works because it's a const reference, so you cannot for example write "unnamedRef2 = 7".

```
int &unnamedRef1 = 5; // DOES NOT COMPILE
const int &unnamedRef2 = 5; // Works as expected
```

The same holds for temporary objects. You cannot have a non-const reference to a temporary object, but a const reference is fine. For example, suppose you have the following function returning an std::string object:

```
std::string getString() { return "Hello world!"; }
```

You can have a const reference to the result of calling getString(), and that const reference keeps the std::string object alive until the reference goes out of scope:

```
std::string& string1 = getString(); // DOES NOT COMPILE
const std::string& string2 = getString(); // Works as expected
```

## Modifying References

A reference always refers to the same variable to which it is initialized; references cannot be changed once they are created. This rule leads to some confusing syntax. If you "assign" a variable to a reference when the reference is declared, the reference refers to that variable. However, if you assign a variable to a reference after that, the variable to which the reference refers is changed to the value of the variable being assigned. The reference is not updated to refer to that variable. Here is a code example:

```
int x = 3, y = 4;
int& xRef = x;
xRef = y; // Changes value of x to 4. Doesn't make xRef refer to y.
```

You might try to circumvent this restriction by taking the address of y when you assign it:

```
xRef = &y; // DOES NOT COMPILE!
```

This code does not compile. The address of y is a pointer, but xRef is declared as a reference to an int, not a reference to a pointer.

Some programmers go even further in their attempts to circumvent the intended semantics of references. What if you assign a reference to a reference? Won't that make the first reference refer to the variable to which the second reference refers? You might be tempted to try this code:

```
int x = 3, z = 5;
int& xRef = x;
int& zRef = z;
zRef = xRef; // Assigns values, not references
```

The final line does not change zRef. Instead, it sets the value of z to 3, because xRef refers to x, which is 3.

> WARNING You cannot change the variable to which a reference refers after it is initialized; you can change only the value of that variable.

## References to Pointers and Pointers to References

You can create references to any type, including pointer types. Here is an example of a reference to a pointer to int:

```
int* intP;
int* &ptrRef = intP;
ptrRef = new int;
*ptrRef = 5;
```

The syntax is a little strange; you might not be accustomed to seeing * and & right next to each other. However, the semantics are straightforward: ptrRef is a reference to intP, which is a pointer to int. Modifying ptrRef changes intP. References to pointers are rare, but can occasionally be useful, as discussed in the “Reference Parameters” section later in this chapter.

Note that taking the address of a reference gives the same result as taking the address of the variable to which the reference refers. Here is an example:

```
int x = 3;
int& xRef = x;
int* xPtr = &xRef; // Address of a reference is pointer to value
*xPtr = 100;
```

This code sets xPtr to point to x by taking the address of a reference to x. Assigning 100 to *xPtr changes the value of x to 100. Writing a comparison “xPtr == xRef” will not compile because of a type mismatch; xPtr is a pointer to an int while xRef is a reference to an int. The comparisons “xPtr == &xRef” and “xPtr == &x” both compile without errors and are both true.

Finally, note that you cannot declare a reference to a reference, or a pointer to a reference. For example, neither “int& &” nor “int*&” is allowed.

## Reference Data Members

As Chapter 9 explains, data members of classes can be references. A reference cannot exist without referring to some other variable. Thus, you must initialize reference data members in the constructor initializer, not in the body of the constructor. The following is a quick example:

```
class MyClass
{
public:
    MyClass(int& ref) : mRef(ref) {}
private:
    int& mRef;
};
```

Consult Chapter 9 for details.

## Reference Parameters

C++ programmers do not often use stand-alone reference variables or reference data members. The most common use of references is for parameters to functions and methods. Recall that the default parameter-passing semantics are pass-by-value: functions receive copies of their arguments. When those parameters are modified, the original arguments remain unchanged. References allow you to specify pass-by-reference semantics for arguments passed to the function. When you use reference parameters, the function receives references to the function arguments. If those references are modified, the changes are reflected in the original argument variables. For example, here is a simple swap function to swap two ints:

```
void swap(int& first, int& second)
{
    int temp = first;
    first = second;
    second = temp;
}
```

You can call it like this:

```
int x = 5, y = 6;
swap(x, y);
```

When swap() is called with the arguments x and y, the first parameter is initialized to refer to x, and the second parameter is initialized to refer to y. When swap() modifies first and second, x and y are actually changed.

Just as you can't initialize normal reference variables with constants, you can't pass constants as arguments to functions that employ pass-by-non-const-reference:

```
swap(3, 4); // DOES NOT COMPILE
```

> NOTE It is possible to pass constants as arguments to functions if you use pass-by-const-reference (discussed later in this chapter) or pass-by-rvalue-reference. Rvalue references are discussed in detail in Chapter 9.

## References from Pointers

A common quandary arises when you have a pointer to something that you need to pass to a function or method that takes a reference. You can “convert” a pointer to a reference in this case by dereferencing the pointer. This action gives you the value to which the pointer points, which the compiler then uses to initialize the reference parameter. For example, you can call swap() like this:

```
int x = 5, y = 6;
int *xp = &x, *yp = &y;
swap(*xp, *yp);
```

## Pass-by-Reference versus Pass-by-Value

Pass-by-reference is required when you want to modify the parameter and see those changes reflected in the variable passed to the function or method. However, you should not limit your use of pass-by-reference to only those cases. Pass-by-reference avoids copying the arguments to the function, providing two additional benefits in some cases:

- 1. Efficiency. Large objects and `structs` could take a long time to copy. Pass-by-reference passes only a reference to the object or `struct` into the function.

- 2. Correctness. Not all objects allow pass-by-value. Even those that do allow it might not support deep copying correctly. As Chapter 9 explains, objects with dynamically allocated memory must provide a custom copy constructor and copy assignment operator in order to support deep copying.

If you want to leverage these benefits, but do not want to allow the original objects to be modified, you should mark the parameters `const`, giving you pass-by-const-reference. This topic is covered in detail later in this chapter.

These benefits to pass-by-reference imply that you should use pass-by-value only for simple built-in types like `int` and `double` for which you don't need to modify the arguments. Use pass-by-`const`-reference or pass-by-reference in all other cases.

## Reference Return Values

You can also return a reference from a function or method. The main reason to do so is efficiency. Instead of returning a whole object, return a reference to the object to avoid copying it unnecessarily. Of course, you can only use this technique if the object in question continues to exist following the function termination.

> WARNING From a function or method, never return a reference to a variable that is locally scoped to that function or method, such as an automatically allocated variable on the stack that will be destroyed when the function ends.

Note that if the type you want to return from your function supports move semantics, discussed in Chapter 9, then returning it by value is almost as efficient as returning a reference.

A second reason to return a reference is if you want to be able to assign to the return value directly as an `lvalue` (the left-hand side of an assignment statement). Several overloaded operators commonly return references. Chapter 9 shows some examples, and you can read about more applications of this technique in Chapter 15.

## Rvalue References

An `rvalue` is anything that is not an lvalue, such as a constant value, or a temporary object or value. Typically, an rvalue is on the right-hand side of an assignment operator. Rvalue references are discussed in detail in Chapter 9, but here is a quick reminder:

```
// lvalue reference parameter
void handleMessage(std::string& message)
{
    cout << "handleMessage with lvalue reference: " << message << endl;
}
```
