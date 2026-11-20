+   More the function calls, slower the execution

+   If values are passed to a function, the function must collect it while defining it

+   Arguments passed to a function are called actual arguments

+   Arguments received by a function are called formal arguments

+   Actual & Formal arguments must match in Number, Order and Type

+   Actual arguments can be constants / variables / expressions

+   Formal arguments must be variables

+   Nested calls are legal. Ex : a = sin ( cos ( b ) );

+   Call within an expression is legal. Ex. : a = sin ( b ) + cos ( c );

+   The error “Unresolved external” usually means there is a mistake in the function name spelling

+   return ( s ) ; - Returns control & value

+   return ; - Returns only control

+   If value is returned from a function, we can choose to ignore it

+   To ensure that no value is returned from a function, use void as the return-type in function definition and its prototype declaration

+   A function by default returns an integer value. If we do not specifically return an integer value then a garbage integer value would be returned

+   A function can return a non-integer value. The type of value must be suitably mentioned in the function definition and its prototype declaration as in :

```
float area ( float r ); /* function prototype declaration */
```

```
float area ( float r ) /* function definition */
```

```
{ .. }
```