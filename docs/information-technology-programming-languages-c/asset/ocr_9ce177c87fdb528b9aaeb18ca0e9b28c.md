initializer (11.6) or when a declarator for a static data member is followed by a brace-or-equal-initializer (12.2). In both cases the bound is calculated from the number of initial elements (say, N) supplied (11.6.1), and the type of the identifier of D is “array of N T”. Furthermore, if there is a preceding declaration of the entity in the same scope in which the bound was specified, an omitted array bound is taken to be the same as in that earlier declaration, and similarly for the definition of a static data member of a class.

+   4 [Example:
+   ```cpp
+   float fa[17], *afp[17];
+   ```
+   declares an array of `float` numbers and an array of pointers to `float` numbers. For another example,
+   ```cpp
+   static int x3d[3][5][7];
+   ```
+   declares a static three-dimensional array of integers, with rank 3 × 5 × 7. In complete detail, `x3d` is an array of three items; each item is an array of five arrays; each of the latter arrays is an array of seven integers. Any of the expressions `x3d`, `x3d[1]`, `x3d[1][j]`, `x3d[1][j][k]` can reasonably appear in an expression. Finally,
+   ```cpp
+   extern int x[10];
+   struct S {
+   static int y[10];
+   };
+   int x[]; // OK: bound is 10
+   int S::y[]; // OK: bound is 10
+   void f() {
+   extern int x[];
+   int i = sizeof(x); // error: incomplete object type
+   }
+   ```
+   — end example ]

+   5 [Note: Conversions affecting expressions of array type are described in 7.2. Objects of array types cannot be modified, see 6.10. — end note ]

+   6 [Note: Except where it had been declared for a class (16.5.5), the subscript operator [] is interpreted in such a way that E1[E2] is identical to *((E1)+(E2)) (8.2.1). Because of the conversion rules that apply to +, if E1 is an array and E2 an integer, then E1[E2] refers to the E2-th member of E1. Therefore, despite its asymmetric appearance, subscripting is a commutative operation. — end note ]

+   7 [Note: A consistent rule is followed for multidimensional arrays. If E is an n-dimensional array of rank i × j × ... × k, then E appearing in an expression that is subject to the array-to-pointer conversion (7.2) is converted to a pointer to an (n − 1)-dimensional array with rank j × ... × k. If the * operator, either explicitly or implicitly as a result of subscripting, is applied to this pointer, the result is the pointer-to (n − 1)-dimensional array, which itself is immediately converted into a pointer. [Example: Consider
+   ```cpp
+   int x[3][5];
+   ```
+   Here x is a 3 × 5 array of integers. When x appears in an expression, it is converted to a pointer to (the first of three) five-membered arrays of integers. In the expression x[i] which is equivalent to *(x+i), x is first converted to a pointer as described; then *i is converted to the type of x, which involves multiplying i by the length the object to which the pointer points, namely five integer objects. The results are added and indirection applied to yield an array (of five integers), which in turn is converted to a pointer to the first of the integers. If there is another subscript the same argument applies again; this time the result is an integer. — end example ] — end note ]

+   8 [Note: It follows from all this that arrays in C++ are stored row-wise (last subscript varies fastest) and that the first subscript in the declaration helps determine the amount of storage consumed by an array but plays no other part in subscript calculations. — end note ]