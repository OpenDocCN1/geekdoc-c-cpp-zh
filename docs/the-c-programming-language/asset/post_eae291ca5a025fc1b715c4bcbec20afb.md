
## 8 Structures, Unions, and Enumerations

> Form a more perfect Union.
> - The people

- Introduction
- Structures
  - struct Layout
  - struct Names
  - Structures and Classes
  - Structures and Arrays
  - Type Equivalence
  - Plain Old Data
  - Fields
- Unions
  - Unions and Classes
  - Anonymous unions
- Enumerations
  - enum classes
  - Plain enums
  - Unnamed enums
- Advice

### 8.1 Introduction

The key to effective use of C++ is the definition and use of user-defined types. This chapter introduces the three most primitive variants of the notion of a user-defined type:

- A struct (a structure) is a sequence of elements (called members) of arbitrary types.
- A union is a struct that holds the value of just one of its elements at any one time.
- An enum (an enumeration) is a type with a set of named constants (called enumerators).
- enum class (a scoped enumeration) is an enum where the enumerators are within the scope of the enumeration and no implicit conversions to other types are provided.

Variants of these kinds of simple types have existed since the earliest days of C++. They are primarily focused on the representation of data and are the backbone of most C-style programming. The notion of a struct as described here is a simple form of a class (§3.2, Chapter 16).

### 8.2 Structures

An array is an aggregate of elements of the same type. In its simplest form, a struct is an aggregate of elements of arbitrary types. For example:

```
struct Address {
    const char *name;    // "Jim Dandy"
    int number;          // 61
    const char *street;  // "South St"
    const char *town;    // "New Providence"
    char state[2];       // "NJ"
    const char *zip;     // "07974"
};
```

This defines a type called Address consisting of the items you need in order to send mail to someone within the USA. Note the terminating semicolon.

Variables of type Address can be declared exactly like other variables, and the individual members can be accessed using the . (dot) operator. For example:

```
void f()
{
    Address jd;
    jd.name = "Jim Dandy";
    jd.number = 61;
}
```

Variables of struct types can be initialized using the {} notation (§6.3.5). For example:

```
Address jd = {
    "Jim Dandy",
    61, "South St",
    "New Providence",
    "NJ", "07974"
};
```

Note that jd.state could not be initialized by the string "NJ". Strings are terminated by a zero character, "\0", so "NJ" has three characters – one more than will fit into jd.state. I deliberately use rather lower-level types for the members to illustrate how that can be done and what kinds of problems it can cause.

Structures are often accessed through pointers using the -> (struct pointer dereference) operator. For example:

```
void print_addr(Address* p)
{
    cout << p->name << '\n'
         << p->number << " " << p->street << '\n'
         << p->town << '\n'
         << p->state[0] << p->state[1] << " " << p->zip << '\n';
}
```

When p is a pointer, p->m is equivalent to (*p).m.

Alternatively, a struct can be passed by reference and accessed using the . (struct member access) operator:

```
void print_addr2(const Address& r)
{
    cout << r.name << '\n'
         << r.number << " " << r.street << " \n"
         << r.town << '\n'
         << r.state[0] << r.state[1] << " " << r.zip << '\n';
}
```

Argument passing is discussed in §12.2.

Objects of structure types can be assigned, passed as function arguments, and returned as the result from a function. For example:

```
Address current;
Address set_current(Address next)
{
    Address prev = current;
    current = next;
    return prev;
}
```

Other plausible operations, such as comparison (== and !=), are not available by default. However, the user can define such operators (§3.2.1.1, Chapter 18).

#### 8.2.1 struct Layout

An object of a struct holds its members in the order they are declared. For example, we might store primitive equipment readout in a structure like this:

```
struct Readout {
    char hour;    // [0:23]
    int value;
    char seq;     // sequence mark ['a'-'z']
};
```

You could imagine the members of a Readout object laid out in memory like this:

![](img/5a770be110e10d07c9c365ae98349a20_217_0.png)

Members are allocated in memory in declaration order, so the address of hour must be less than the address of value. See also §8.2.6.

However, the size of an object of a struct is not necessarily the sum of the sizes of its members. This is because many machines require objects of certain types to be allocated on architecture-dependent boundaries or handle such objects much more efficiently if they are. For example, integers are often allocated on word boundaries. On such machines, objects are said to have to be properly aligned (§6.2.9). This leads to “holes” in the structures. A more realistic layout of a Readout on a machine with 4-byte int would be:

![](img/5a770be110e10d07c9c365ae98349a20_218_0.png)

In this case, as on many machines, `sizeof(Readout)` is 12, and not 6 as one would naively expect from simply adding the sizes of the individual members.

You can minimize wasted space by simply ordering members by size (largest member first). For example:

```
struct Readout {
    int value;
    char hour; // [0:23]
    char seq; // sequence mark ['a':'z']
};
```

This would give us:

![](img/5a770be110e10d07c9c365ae98349a20_218_1.png)

Note that this still leaves a 2-byte “hole” (unused space) in a `Readout` and `sizeof(Readout)`=8. The reason is that we need to maintain alignment when we put two objects next to each other, say, in an array of `Readouts`. The size of an array of 10 `Readout` objects is 10*`sizeof(Readout)`.

It is usually best to order members for readability and sort them by size only if there is a demonstrated need to optimize.

Use of multiple access specifiers (i.e., `public`, `private`, or `protected`) can affect layout (§20.5).

#### 8.2.2 struct Names

The name of a type becomes available for use immediately after it has been encountered and not just after the complete declaration has been seen. For example:

```
struct Link {
    Link* previous;
    Link* successor;
};
```

However, it is not possible to declare new objects of a `struct` until its complete declaration has been seen. For example:

```
struct No_good {
    No_good member; // error: recursive definition
};
```

This is an error because the compiler is not able to determine the size of `No_good`. To allow two (or more) structs to refer to each other, we can declare a name to be the name of a struct. For example:

```cpp
struct List;  // struct name declaration: List to be defined later
```

```cpp
struct Link {
    Link* pre;
    Link* suc;
    List* member_of;
    int data;
};
```

```cpp
struct List {
    Link* head;
};
```

Without the first declaration of List, use of the pointer type List* in the declaration of Link would have been a syntax error.

The name of a struct can be used before the type is defined as long as that use does not require the name of a member or the size of the structure to be known. However, until the completion of the declaration of a struct, that struct is an incomplete type. For example:

```cpp
struct S; // "S" is the name of some type
```

```cpp
extern S a;
S f();
void g(S);
S* h(S);
```

However, many such declarations cannot be used unless the type S is defined:

```cpp
void k(S* p)
{
    S a;        // error: S not defined; size needed to allocate

    f();        // error: S not defined; size needed to return value
    g(a);       // error: S not defined; size needed to pass argument
    p->m = 7;   // error: S not defined; member name not known

    S* q = h(p);  // ok: pointers can be allocated and passed
    q->m = 7;     // error: S not defined; member name not known
}
```

For reasons that reach into the prehistory of C, it is possible to declare a struct and a non-struct with the same name in the same scope. For example:

```cpp
struct stat { ... };
int stat(char*, struct stat* buf);
```

In that case, the plain name (stat) is the name of the non-struct, and the struct must be referred to with the prefix struct. Similarly, the keywords class (§8.3), and enum (§8.4) can be used as prefixes for disambiguation. However, it is best not to overload names to make such explicit disambiguation necessary.
