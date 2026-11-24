```
y = SQUARE (v);
```

assigns the value of v2 to y. Think about what would happen in the case of the following statement:

```
y = SQUARE (v + 1);
```

This statement does not assign the value of (v + 1)2 to y, as you would expect. Because the preprocessor performs a literal text substitution of the argument into the macro definition, the preceding expression is actually evaluated as follows:

```
y = v + 1 * v + 1;
```

This obviously does not produce the expected results. To handle this situation properly, parentheses are needed in the definition of the SQUARE macro:

Click here to view code image

```
#define SQUARE(x) ( (x) * (x) )
```

Even though the previous definition might look strange, remember that the entire expression as given to the SQUARE macro is literally substituted wherever x appears in the definition. With your new macro definition for SQUARE, the statement

```
y = SQUARE (v + 1);
```

is then correctly evaluated as

```
y = ( (v + 1) * (v + 1) );
```

The following macro lets you easily create new fractions from your Fraction class on-the-fly:

Click here to view code image

```
#define MakeFract(x,y) ([[Fraction alloc] initWith: x over: y])
```

Then you can write expressions such as

Click here to view code image

```
myFract = MakeFract (1, 3); // Make the fraction 1/3
```

The conditional expression operator can be particularly handy when defining macros. The following defines a macro called MAX that gives the maximum of two values:

Click here to view code image

```
#define MAX(a,b) ( (a) > (b) ? (a) : (b) )
```

This macro enables you to subsequently write statements such as this:

Click here to view code image

```
limit = MAX (x + y, minValue);
```

This assigns to limit the maximum of x + y and minValue. Parentheses are placed around the entire MAX definition to ensure that an expression such as this is evaluated properly:

```
MAX (x, y) * 100
```

Parentheses are individually placed around each argument to ensure that expressions such as the following are correctly evaluated: