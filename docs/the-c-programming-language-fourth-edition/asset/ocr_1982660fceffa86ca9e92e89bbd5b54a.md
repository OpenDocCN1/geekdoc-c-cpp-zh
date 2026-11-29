A T* can be implicitly converted to a const T* (§7.5). Similarly, a T& can be implicitly con-ptg10564057 verted to a const T& .

# 10.5.2.4 Pointer-to-Member Conversions

Pointers and references to members can be implicitly converted as described in §20.6.3.

# 10.5.2.5 Boolean Conversions

Pointer, integral, and floating-point values can be implicitly converted to bool (§6.2.2). A nonzero value converts to true; a zero value converts to false. For example: void f(int* p, int i)

```
{

bool is_not_zero = p;

// true if p!=0

bool b2 = i;

// true if i!=0

// ...

}
```

270 Expressions

Chapter 10

The pointer-to-bool conversion is useful in conditions, but confusing elsewhere: void fi(int);

```
void fb(bool);
```