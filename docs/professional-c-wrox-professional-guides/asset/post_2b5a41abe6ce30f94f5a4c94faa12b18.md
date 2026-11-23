
The keyword const has two related roles. It can mark variables or parameters, and it can mark methods. This section provides a definitive discussion of these two meanings.

## const Variables and Parameters

You can use const to “protect” variables by specifying that they cannot be modified. As Chapters 1 and 5 explain, one important use of this keyword is as a replacement for #define to declare constants. This use of const is its most straightforward application. For example, you could declare the constant PI like this:

```
const double PI = 3.14159;
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_314_0.png)

Code snippet from ConstNConst.cpp

You can mark any variable const, including global variables and class data members.

You can also use const to specify that parameters to functions or methods should remain unchanged. For example, the following function accepts a const parameter. In the body of the function, you cannot modify the param integer. If you do try to modify it, the compiler will generate an error.

```
void func(const int param)
{
    // Not allowed to change param...
}
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_314_1.png)

Code snippet from ConstNConst.cpp

The following subsections discuss two special kinds of const variables or parameters in more detail: const pointers and const references.

## const Pointers

When a variable contains one or more levels of indirection via a pointer, applying const becomes trickier. Consider the following lines of code:

```
int* ip;
ip = new int[10];
ip[4] = 5;
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_314_2.png)

Code snippet from ConstNConst.cpp

Suppose that you decide to apply const to ip. Set aside your doubts about the usefulness of doing so for a moment, and consider what it means. Do you want to prevent the ip variable itself from being changed, or do you want to prevent the values to which it points from being changed? That is, do you want to prevent the second line or the third line in the previous example?

In order to prevent the pointed-to value from being modified (as in the third line), you can add the keyword const to the declaration of ip like this:

```
const int* ip;
ip = new int[10];
ip[4] = 5; // DOES NOT COMPILE!
```

Now you cannot change the values to which ip points.

An alternative, but semantically equivalent way to write this is as follows:

```
int const* ip;
ip = new int[10];
ip[4] = 5; // DOES NOT COMPILE!
```

Putting the const before or after the int makes no difference in its functionality.

If you want instead to mark ip itself const (not the values to which it points), you need to write this:

```
int* const ip = nullptr;
ip = new int[10]; // DOES NOT COMPILE!
ip[4] = 5; // Error: dereferencing a null pointer
```

Now that ip itself cannot be changed, the compiler requires you to initialize it when you declare it, either with nullptr as in the preceding code or with newly allocated memory as follows:

```
int* const ip = new int[10];
ip[4] = 5;
```

You can also mark both the pointer and the values to which it points const like this:

```
int const* const ip = nullptr;
```

An alternative but equivalent syntax is the following:

```
const int* const ip = nullptr;
```

Although this syntax might seem confusing, there is actually a very simple rule: the const keyword applies to whatever is directly to its left. Consider this line again:

```
int const* const ip = nullptr;
```

From left to right, the first const is directly to the right of the word int. Thus, it applies to the int to which ip points. Therefore, it specifies that you cannot change the values to which ip points. The second const is directly to the right of the *. Thus, it applies to the pointer to the int, which is the ip variable. Therefore, it specifies that you cannot change ip (the pointer) itself.

> const applies to the level of indirection directly to its left.

The reason this rule becomes confusing is an exception: The first const can go before the variable like this:

```
const int* const ip = nullptr;
```

This “exceptional” syntax is used much more commonly than the other syntax.

You can extend this rule to any number of levels of indirection. For example:

```
const int * const * const * const ip = nullptr;
```

> Another easy to remember rule to figure out complicated variable declarations: read from right to left. Take for example “int const * ip.” Reading this from right to left gives us “ip is a const pointer to an int.” On the other hand, “int const * ip” will read as “ip is a pointer to a const int.”

## const References

const applied to references is usually simpler than const applied to pointers for two reasons. First, references are const by default, in that you can’t change to what they refer. So, C++ does not allow you to mark a reference variable explicitly const. Second, there is usually only one level of indirection with references. As explained earlier, you can't create a reference to a reference. The only way to get multiple levels of indirection is to create a reference to a pointer.

Thus, when C++ programmers refer to a “const reference,” they mean something like this:

```
int z;
const int& zRef = z;
zRef = 4; // DOES NOT COMPILE
```

Code snippet from Const&Const.cpp

By applying const to the int, you prevent assignment to zRef, as shown. Remember that const int& zRef is equivalent to int const& zRef. Note, however, that marking zRef const has no effect on z. You can still modify the value of z by changing it directly instead of through the reference.

const references are used most commonly as parameters, where they are quite useful. If you want to pass something by reference for efficiency, but don’t want it to be modifiable, make it a const reference. For example:

```
void DoSomething(const BigClass& arg)
{
    // Implementation here
}
```

Code snippet from Const&Const.cpp

> Your default choice for passing objects as parameters should be const reference. You should only omit the const, if you explicitly need to change the object.

## const Methods

Chapter 7 explains that you can mark a class method const. That specification prevents the method from modifying any non-mutable data members of the class. Consult Chapter 7 for an example.

## C++11 The constexpr Keyword

The constexpr keyword is new in C++11. C++ always had the notion of constant expressions and in some circumstances, constant expressions are required. For example when defining an array, the size of the array needs to be a constant expression. Because of this restriction, the following piece of code is not valid in C++.

```
const int getArraySize() { return 32; }

int main()
{
    int myArray[getArraySize()]; // Invalid in C++
    return 0;
}
```

Using the new constexpr keyword, the getArraySize() function can be redefined as follows:

![](img/54b594caaf7430c479dc1b5dd490a4e6_318_0.png)

```
constexpr int getArraySize() { return 32; }
int main()
{
    int myArray[getArraySize()]; // OK with C++11
    return 0;
}
```

Code snippet from Constexpr/constexpr.cpp

You can even do something like this:

```
int myArray[getArraySize() + 1]; // OK with C++11
```

The benefit of using constexpr is that the compiler can optimize your code much better during the compilation process. Declaring a function as constexpr imposes a few limitations on what that function can do.

- If the constexpr function is a member of a class, the function cannot be virtual.
- The return type of the function should be a literal type or a reference to a literal type. It cannot be void.
- All the function arguments should be literal types or references to literal types.
- The function body should be in the form (return expression;) where expression is a constant expression after argument substitution. expression is allowed to call other constexpr functions.
- A constexpr function cannot be called until it's defined in the translation unit because the compiler needs to know the complete definition.

These limitations are in place because the compiler must be able to evaluate a constexpr function at compile time.

By defining a constexpr constructor you can create constant expression variables of user-defined types. A constexpr constructor should satisfy the following requirements.

- All the constructor arguments should be literal types or references to literal types.
- The constructor body cannot be a function-try-block.
- The constructor body should be empty.
- All data members should be initialized with constant expressions.
