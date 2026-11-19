
- 2. In connection with references, the ampersand is used only in the declaration of a reference. Hence, it appears only between the type name and the reference name as it is declared.

> **NOTE**
> For reference declarations, we recommend placing the ampersand immediately to the right of the type name:
> `Type& ref(initval);`

## 1.17 const* and *const

Suppose that you have a pointer `ptr` storing the address of a variable `vbl`:

```
Type* ptr = &vbl;
```

When using a pointer, two objects are involved: the pointer itself and the object pointed to. That means there are three possible layers of protection that can be imposed with `const`.

- 1. If you want to make sure that `ptr` cannot point to any other memory location (i.e., cannot store a different address), you can write it one of two ways:

```
Type* const ptr = &vbl;
Type* const ptr (&vbl);
```

The pointer is a `const`, but the addressed object can be changed.

- 2. If you want to make sure that the value of `vbl` cannot be changed by dereferencing `ptr`, you can write it in two ways:

```
const Type* ptr = &vbl;
const Type* ptr (&vbl);
```

In this case, the addressed object is a constant, but the pointer is not.

- 3. If you want to impose `both` kinds of protection, you can write

```
const Type* const ptr = &vbl;
const Type* const ptr (&vbl);
```

Here is a good way to remember which is which: Read each of the following definitions from right to left (starting with the defined variable).

```
const char* x = 0;    /* x is a pointer to const char */
char* const y = 0;    /* y is a const pointer to char   */
const char* const z = 0; /* z is a const pointer to const char */
```

## Volatile

volatile is another keyword that can modify variables and pointer definitions. It can be used in the same places that const can be used. volatile can be thought of as almost the opposite of const: It marks something that can be modified at any time, perhaps by another program or another thread. It is a hint to the compiler that there should be no optimization during access to it.

It can be used for variables, but more commonly, it is used for pointers. Like const, it can be applied to the pointer or the addressed memory. To declare a regular pointer to volatile memory, use this form:

```
volatile char* vcharptr;
```

To declare a volatile pointer to regular memory, use this form:

```
char* volatile vptrchar;
```

Example 1.30 demonstrates the two kinds of protection.

### EXAMPLE 1.30 src/constptr/constptr.cpp

```
#include <QTextStream>

int main() {
    QTextStream cout(stdout);
    int m1(11), m2(13);
    const int* n1(m1);
    int* const n2(m2);
    // First snapshot
    cout << "n1 = " << n1 << " \t" << *n1 << "\n";
    cout << "n2 = " << n2 << " \t" << *n2 << endl;
    n1 = &m2;
    //n1 = 15;       1
    //m1 = 17;       2
    //n2 = &m1;      3
    *n2 = 16;      4
    // Second snapshot
    cout << "n1 = " << n1 << " \t" << *n1 << "\n";
    cout << "n2 = " << n2 << '\t' << *n2 << endl;
    return 0;
}
```

## Output:

src/constptr> ./constptr
n1 = 0xbffff504 11
n2 = 0xbffff500 13
n1 = 0xbffff500 16
n2 = 0xbffff500 16
src/constptr>

- 1 Error: assignment of read-only location
- 2 m2 is an ordinary int variable; okay to assign
- 3 Error: assignment of read-only variable n2
- 4 Okay to change target

Figure 1.5 shows two snapshots of memory at the noted spots in Example 1.29 to help clarify what is happening when the program runs. Notice that the program produces a memory leak.

![](img/12fdd2321a174fc4308428425c32fe0d_93_0.png)

FIGURE 1.5 Memory Snapshots

An object that is read-only when accessed through one pointer may be changeable when accessed through another pointer. This fact is commonly exploited in the design of functions.

```
char* strcpy(char* dst, const char* src); // strcpy cannot change *src
```

It is okay to assign the address of a variable to a pointer to const. It is an error to assign the address of a const object to an unrestricted (i.e., non-const) pointer variable because that would allow the const object's value to be changed.

```
int a = 1;
const int c = 2;
const int* p1 = &c; // okay
const int* p2 = &a; // okay
int* p3 = &c; // error
*p3 = 5; // error
```

It is good programming practice to use const to protect pointer and reference parameters that do not need to be altered by the action of a function. Read-only reference parameters provide the power and efficiency of pass-by-reference with the safety of pass-by-value (Section 5.5).

## 1.18 Review Questions

- 1. What is a stream? What kinds of streams are there?
- 2. Give one reason to use an ostream.
- 3. What is the main difference between getline and the >> operator?
- 4. What is the type of each expression in the following list?
  - 1. 3.14
  - 2. 'D'
  - 3. "d"
  - 4. 6
  - 5. 6.2f
  - 6. "something stringy"
  - 7. false
- 5. In Example 1.31, identify the type and value of each numbered item.

### EXAMPLE 1.31 src/types/types.cpp

```
#include <QTextStream>

int main() {
    QTextStream cout (stdout);
    int i = 5;
    int j = 6;
    int * p = &i;
    int & r = i;
    int * rp;
    rrp = (*p);
    i = 10;
    p = &j;
    rpr = 7;
    r = 8;
    cout << "i=" << i << " j=" << j << endl;
    return 0;
}
```

- 1 *p: ______
- 2 *p: ______
- 3 *p: ______
- 4 rpr: ______
- 5 i: ______ j: ______

- 6. What is the difference between a pointer and a reference?
- 7. What is the keyword const used for? Why and how would you use it in a program?
- 8. What is the address-of operator? Why and how would you use it in a program?
- 9. What is the dereference operator? Why and how would you use it in a program?
- 10. What is a null pointer? Why would you define one in a program?
- 11. What is a memory leak? What would cause one in a program?

- 12. What might cause a segmentation fault (or, in Windows, a general protection fault)?

- 13. What are the possible uses of const when dealing with pointers?

- 14. What is a function's signature?

- 15. What is meant by the term “function overloading”?

- 16. Why is it an error to have two functions with the same signature but different return types in one scope?

- 17. Why does main(int argc, char* argv[]) sometimes have parameters? What are they used for?

## 1.18.1 Points of Departure

- 1. See Section 21.1 to learn more about how pointers can be used or misused.

- 2. See Chapter 19 to learn more about how pointers and types can be converted.

## Top of the class

This chapter provides an introduction to classes and objects and how member functions operate on objects. Classes and objects can be arranged in different structures, and this chapter presents some ways to describe the relationships between them. UML is introduced. static and const members are explained. Constructors, destructors, copy operations, and friends are discussed.

## 2.1 First, There Was struct

In the C language, the struct keyword enables the programmer to define a structured chunk of memory that can store a heterogeneous set of data. Example 2.1 shows the definition of a structured piece of memory composed of smaller chunks of memory.

```
EXAMPLE 2.1 src/structdemo/demostruct.h
[ . . . ]
struct Fraction {
    int numerator, denom;
    string description;
};
[ . . . ]
```

Each smaller chunk (numer, denom, description) of the struct is accessible by name. The smaller chunks are called data members or, sometimes, fields. Code that is external to the struct definition is called client code. Example 2.2 shows how client code can use a struct as a single entity.

### EXAMPLE 2.2 src/structdemo/destruct.cpp

```
{ . . . }
void printFraction(Fraction f) {
    cout << f.numer << "/" << f.denom << endl;
    cout << " =? " << f.description << endl;
}

int main() {
    Fraction f1;
    f1.numer = 4;
    f1.denom = 5;
    f1.description = "four fifths";
    Fraction f2 = { 2, 3, "two thirds"};

    f1.numer = f1.numer + 2;
    printFraction(f1);
    printFraction(f2);
    return 0;
}
```

## Output:

6/5
=? four fifths
2/3
=? two thirds

- 1 Passing a struct by value could be expensive if it has large components.
- 2 Member initialization.
- 3 Client code can change individual data members.

The printFraction() function in this application displays the individual data members on the screen in its own peculiar way. Notice also that the client code was able to produce a Fraction that has an incorrect description.
