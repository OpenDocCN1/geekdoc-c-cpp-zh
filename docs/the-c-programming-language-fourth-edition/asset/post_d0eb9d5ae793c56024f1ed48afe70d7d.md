
```cpp
void f()
{
    double a1[10];
    double a2[5];
    double a3[100];
    comp(a1);
    comp(a2); // disaster!
    comp(a3); // uses only the first 10 elements
}
```

This code looks sane, but it is not. The code compiles, but the call **comp(a2)** will write beyond the bounds of **a2**. Also, anyone who guessed that the array was passed by value will be disappointed: the writes to **arg[i]** are writes directly to the elements of **comp()**'s argument, rather than to a copy.

The function could equivalently have been written as

```cpp
void comp(double* arg)
{
    for (int i=0; i!=10; ++i)
        arg[i]+=99;
}
```

Now the insanity is (hopefully) obvious. When used as a function argument, the first dimension of an array is simply treated as a pointer. Any array bound specified is simply ignored. This implies that if you want to pass a sequence of elements without losing size information, you should not pass a built-in array. Instead, you can place the array inside a class as a member (as is done for `std::array`) or define a class that acts as a handle (as is done for `std::string` and `std::vector`).

If you insist on using arrays directly, you will have to deal with bugs and confusion without getting noticeable advantages in return. Consider defining a function to manipulate a two-dimensional matrix. If the dimensions are known at compile time, there is no problem:

```cpp
void print_m35(int m[3][5])
{
    for (int i = 0; i!=3; i++) {
        for (int j = 0; j!=5; j++)
            cout << m[i][j] << '\t';
        cout << '\n';
    }
}
```

## Section 7.4.3: Passing Arrays

A matrix represented as a multidimensional array is passed as a pointer (rather than copied; §7.4).

The first dimension of an array is irrelevant to finding the location of an element; it simply states how many elements (here, 3) of the appropriate type (here, `int[5]`) are present. For example, look at the layout of `ma` above and note that by knowing only that the second dimension is 5, we can locate `ma[i][5]` for any `i`. The first dimension can therefore be passed as an argument:

```cpp
void print_mi5(int m[][5], int dim1)
{
    for (int i = 0; i!=dim1; i++) {
        for (int j = 0; j!=5; j++)
            cout << m[i][j] << '\t';
        cout << '\n';
    }
}
```

When both dimensions need to be passed, the “obvious solution” does not work:

```cpp
void print_mij(int m[][], int dim1, int dim2)
// doesn't behave as most people would think
{
    for (int i = 0; i!=dim1; i++) {
        for (int j = 0; j!=dim2; j++)
            cout << m[i][j] << '\t';
            // surprise!
        cout << '\n';
    }
}
```

Fortunately, the argument declaration `m[][]` is illegal because the second dimension of a multidimensional array must be known in order to find the location of an element. However, the expression `m[i][j]` is (correctly) interpreted as `*(*(m+i)+j)`, although that is unlikely to be what the programmer intended. A correct solution is:

```cpp
void print_mij(int* m, int dim1, int dim2)
{
    for (int i = 0; i!=dim1; i++) {
        for (int j = 0; j!=dim2; j++)
            cout << m[i*dim2+j] << '\t'; // obscure
        cout << '\n';
    }
}
```

The expression used for accessing the members in `print_mij()` is equivalent to the one the compiler generates when it knows the last dimension.

To call this function, we pass a matrix as an ordinary pointer:

```cpp
int test()
{
    int v[3][5] = {
        {0,1,2,3,4}, 
        {10,11,12,13,14}, 
        {20,21,22,23,24}
    };
    
    print_m35(v);
    print_mi5(v, 3);
    print_mij(&v[0][0], 3, 5);
}
```

Note the use of `&v[0][0]` for the last call; `v[0]` would do because it is equivalent, but `v` would be a type error. This kind of subtle and messy code is best hidden. If you must deal directly with multidimensional arrays, consider encapsulating the code relying on it. In that way, you may ease the task of the next programmer to touch the code. Providing a multidimensional array type with a proper subscripting operator saves most users from having to worry about the layout of the data in the array (§29.2.2, §40.5.2).

The standard `vector` (§31.4) doesn’t suffer from these problems.

## 7.5 Pointers and const

C++ offers two related meanings of “constant”:

- `constexpr`: Evaluate at compile time (§2.2.3, §10.4).
- `const`: Do not modify in this scope (§2.2.3).

Basically, **constexpr**'s role is to enable and ensure compile-time evaluation, whereas **const**'s primary role is to specify immutability in interfaces. This section is primarily concerned with the second role: interface specification.

Many objects don't have their values changed after initialization:

- Symbolic constants lead to more maintainable code than using literals directly in code.
- Many pointers are often read through but never written through.
- Most function parameters are read but not written to.

To express this notion of immutability after initialization, we can add **const** to the definition of an object. For example:

```cpp
const int model = 90;
// model is a const

const int v[] = { 1, 2, 3, 4 };
// v[i] is a const

const int x;
// error: no initializer
```

Because an object declared **const** cannot be assigned to, it must be initialized.

Declaring something `const` ensures that its value will not change within its scope:

```cpp
void f()
{
    model = 200;
    // error
    v[2] = 3;
    // error
}
```

Note that `const` modifies a type; it restricts the ways in which an object can be used, rather than specifying how the constant is to be allocated. For example:

```cpp
void g(const X* p)
{
    // can't modify *p here
}

void h()
{
    X val; // val can be modified here
    g(&val);
    // ...
}
```

When using a pointer, two objects are involved: the pointer itself and the object pointed to. “Prefixing” a declaration of a pointer with `const` makes the object, but not the pointer, a constant. To declare a pointer itself, rather than the object pointed to, to be a constant, we use the declarator operator `*const` instead of plain `*`. For example:

```cpp
void f1(char* p)
{
    char s[] = "Gorm";
    
    const char* pc = s;
    // pointer to constant
    pc[3] = 'g';
    // error: pc points to constant
    pc = p;
    // OK
    
    char *const cp = s;
    // constant pointer
    cp[3] = 'a';
    // OK
    cp = p;
    // error: cp is constant
    
    const char *const epc = s;
    // const pointer to const
    epc[3] = 'a';
    // error: epc points to constant
    epc = p;
    // error: epc is constant
}
```

The declarator operator that makes a pointer constant is `*const`. There is no `const*` declarator operator, so a `const` appearing before the `*` is taken to be part of the base type. For example:

```cpp
char *const cp;
// const pointer to char

char const* pc; 
// pointer to const char

const char* pc2; 
// pointer to const char
```

Some people find it helpful to read such declarations right-to-left, for example, “cp is a const pointer to a char” and “pc2 is a pointer to a char const.”

An object that is a constant when accessed through one pointer may be variable when accessed in other ways. This is particularly useful for function arguments. By declaring a pointer argument `const`, the function is prohibited from modifying the object pointed to. For example:

```cpp
const char* strchr(const char* p, char c);
// find first occurrence of c in p

char* strchr(char* p, char c);
// find first occurrence of c in p
```

The first version is used for strings where the elements mustn’t be modified and returns a pointer to **const** that does not allow modification. The second version is used for mutable strings.

You can assign the address of a non-**const** variable to a pointer to constant because no harm can come from that. However, the address of a constant cannot be assigned to an unrestricted pointer because this would allow the object’s value to be changed. For example:

```cpp
void f40()
{
    int a = 1;
    const int c = 2;
    
    const int* p1 = &c; // OK
    const int* p2 = &a; // OK
    int* p3 = &c;
    // error: initialization of int* with const int*
    
    *p3 = 7;
    // try to change the value of c
}
```
