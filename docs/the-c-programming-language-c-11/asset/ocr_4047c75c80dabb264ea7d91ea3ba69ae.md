# 8.2 Structures

An array is an aggregate of elements of the same type. In its simplest form, a **struct** is an aggregate of elements of arbitrary types. For example:

```
```c
struct Address {
    const char* name;   // "Jim Dandy"
    int number;         // 61
    const char* street; // "South St"
    const char* town;   // "New Providence"
    char state[2];      // "N", 'J'
    const char* zip;    // "07974"
};
```
```

This defines a type called **Address** consisting of the items you need in order to send mail to someone within the USA. Note the terminating semicolon.

Variables of type **Address** can be declared exactly like other variables, and the individual *members* can be accessed using the `.` (dot) operator. For example:

```
```c
void f()
{
    Address jd;
    jd.name = "Jim Dandy";
    jd.number = 61;
}
```
```

Variables of **struct** types can be initialized using the `{}` notation (§6.3.5). For example:

```
```c
Address jd = {
        "Jim Dandy",
        61, "South St",
        "New Providence",
        {'N', 'J'}, "07974"
    };
```
```

Note that **jd.state** could not be initialized by the string "NJ". Strings are terminated by a zero character, '\0', so "NJ" has three characters – one more than will fit into **jd.state**. I deliberately use rather low-level types for the members to illustrate how that can be done and what kinds of problems it can cause.

Structures are often accessed through pointers using the `->` (**struct** pointer dereference) operator. For example:

```
```c
void print_addr(Address* p)
{
    cout << p->name << '\n'
         << p->number << ' ' << p->street << '\n'
         << p->town << '\n'
         << p->state[0] << p->state[1] << ' ' << p->zip << '\n';
}
```
```