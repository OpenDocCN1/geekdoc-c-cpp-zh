```
// ...
}
```

In a declaration, the unary suffix & means “reference to.” A reference is similar to a pointer, except that you don’t need to use a prefix * to access the value referred to by the reference. Also, a reference cannot be made to refer to a different object after its initialization. When used in declarations, operators (such as & , * , and []) are called declarator operators: T a[n]; // T[n]: array of n Ts (§7.3)

```
T* p; // T*: pointer to T (§7.2)
```

```
T& r;
```

```
// T&: reference to T (§7.7)
```

**T f(A);** // T(A): function taking an argument of type A returning a result of type T (§2.2.1) We try to ensure that a pointer always points to an object, so that dereferencing it is valid. When we don’t have e an object to point to or if we need to represent the notion of “no object available”

(e.g., for an end of a list), we give the pointer the value **nullptr** (“the null pointer”). There is only one **nullptr** shared by all pointer types:

```
**double* pd = nullptr;**
```

```
**Link<Record>* lst = nullptr; // pointer to a Link to a Record int x = nullptr;**
```

```
// error : nullptr is a pointer not an integer
```

It is often wise to check that a pointer argument that is supposed to point to something, actually points to something:

```
**int count_x(char* p, char x)**
```

```
// count the number of occurrences of x in p[]
```