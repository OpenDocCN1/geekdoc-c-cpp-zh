+   (8.4) — otherwise, the object is zero-initialized.

9 A program that calls for default-initialization or value-initialization of an entity of reference type is ill-formed.

> 10 [Note: Every object of static storage duration is zero-initialized at program startup before any other initialization takes place. In some cases, additional initialization is done later. — end note]

11 An object whose initializer is an empty set of parentheses, i.e., (), shall be value-initialized.

> [Note: Since () is not permitted by the syntax for initializer,
> X a();
> is not the declaration of an object of class X, but the declaration of a function taking no argument and
> returning an X. The form () is permitted in certain other initialization contexts (5.3.4, 5.2.3, 12.6.2). — end note]

12 If no initializer is specified for an object, the object is default-initialized. When storage for an object with automatic or dynamic storage duration is obtained, the object has an indeterminate value, and if no initialization is performed for the object, that object retains an indeterminate value until that value is replaced (5.18). [Note: Objects with static or thread storage duration are zero-initialized, see 3.6.2. — end note] If an indeterminate value is produced by an evaluation, the behavior is undefined except in the following cases:

+   (12.1) — If an indeterminate value of unsigned narrow character type (3.9.1) is produced by the evaluation of:

+   (12.1.1) — the second or third operand of a conditional expression (5.16),

+   (12.1.2) — the right operand of a comma expression (5.19),

+   (12.1.3) — the operand of a cast or conversion to an unsigned narrow character type (4.8, 5.2.3, 5.2.9, 5.4), or

+   (12.1.4) — a discarded-value expression (Clause 5),

then the result of the operation is an indeterminate value.

+   (12.2) — If an indeterminate value of unsigned narrow character type is produced by the evaluation of the right operand of a simple assignment operator (5.18) whose first operand is an lvalue of unsigned narrow character type, an indeterminate value replaces the value of the object referred to by the left operand.

+   (12.3) — If an indeterminate value of unsigned narrow character type is produced by the evaluation of the initialization expression when initializing an object of unsigned narrow character type, that object is initialized to an indeterminate value.

```
[Example:
int f(bool b) {
  unsigned char c;
  unsigned char d = c;        // OK, d has an indeterminate value
  int e = d;                  // undefined behavior
  return b ? d : 0;           // undefined behavior if b is true
}
— end example]
```

13 An initializer for a static member is in the scope of the member's class. [Example:

```
int a;
struct X {
  static int a;
  static int b;
};
int X::a = 1;
```