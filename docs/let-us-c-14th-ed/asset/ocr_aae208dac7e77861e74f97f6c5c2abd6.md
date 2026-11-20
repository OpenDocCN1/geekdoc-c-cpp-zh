(h) Inserting a semicolon at the end of a macro definition. This might create a problem as shown below.

```
# define UPPER 25 ;
```

would lead to a syntax error if used in an expression, such as:

```
if ( counter == UPPER )
```

This is because on preprocessing, the if statement would take the form

```
if ( counter == 25 ; )
```

(i) Omitting parentheses around a macro expansion. Consider the following macro:

```
# define SQR(x) x * x
```

If we use this macro as,

```
int a ;
a = 25 / SQR ( 5 ) ;
```

we expect the value of a to be 1, whereas it turns out to be 25. This so happens, because, on preprocessing, the statement takes the following form:

```
a = 25 / 5 * 5 ;
```

(j) Leaving a blank space between the macro template and the macro expansion.

```
# define ABS (a) ( a = 0 ? a : -a )
```