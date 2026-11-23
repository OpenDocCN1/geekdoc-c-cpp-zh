The keyword const has two related roles. It can mark variables or parameters, and it can mark methods. This section provides a definitive discussion of these two meanings.

# const Variables and Parameters

You can use const to “protect” variables by specifying that they cannot be modified. As Chapters 1 and 5 explain, one important use of this keyword is as a replacement for #define to declare constants. This use of const is its most straightforward application. For example, you could declare the constant PI like this:

```
const double PI = 3.14159;
```

![](bbox=[0.11, 0.28, 0.16, 0.33])

Code snippet from ConstNConst.cpp

You can mark any variable const, including global variables and class data members.

You can also use const to specify that parameters to functions or methods should remain unchanged. For example, the following function accepts a const parameter. In the body of the function, you cannot modify the param integer. If you do try to modify it, the compiler will generate an error.

```
void func(const int param)
{
    // Not allowed to change param...
}
```

![](bbox=[0.11, 0.46, 0.16, 0.51])

Code snippet from ConstNConst.cpp

The following subsections discuss two special kinds of const variables or parameters in more detail: const pointers and const references.

# const Pointers

When a variable contains one or more levels of indirection via a pointer, applying const becomes trickier. Consider the following lines of code:

```
int* ip;
ip = new int[10];
ip[4] = 5;
```

![](bbox=[0.11, 0.7, 0.16, 0.75])

Code snippet from ConstNConst.cpp

Suppose that you decide to apply const to ip. Set aside your doubts about the usefulness of doing so for a moment, and consider what it means. Do you want to prevent the ip variable itself from being changed, or do you want to prevent the values to which it points from being changed? That is, do you want to prevent the second line or the third line in the previous example?