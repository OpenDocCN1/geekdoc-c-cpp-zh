# Results

The relational operators, ==, <=, etc., produce Boolean results. The meaning and result type of user-defined operators are determined by their declarations (§18.2).

Where logically feasible, the result of an operator that takes an lvalue operand is an lvalue denoting that lvalue operand. For example:

```
void f(int x, int y)
{
int j = x = y;
// the value of x=y is the value of x after the assignment
int* p = &+++x; // p points to x
int* q = &(x++); // error : x++ is not an lvalue (it is not the value stored in
x) int* p2 = &(x>y?x:y);
// address of the int with the larger value
int& r = (x<y)?x:1;
// error : 1 is not an lvalue
}
```

If both the second and third operands of ?: are lvalues and have the same type, the result is of that type and is an lvalue. Preserving lvalues in this way allows greater flexibility in using operators.

This is particularly useful when writing code that needs to work uniformly and efficiently with both built-in and user-defined types (e.g., when writing templates or programs that generate C++ code).