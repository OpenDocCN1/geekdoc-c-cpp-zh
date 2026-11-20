```
void someFunction()
{
 int a;
 a = 7; // OK, a is in scope
 ...
 b = 7; // WRONG, b is not in scope at this point
 int b;
 ...
}
```

After the function in which an automatic variable is declared returns, the variable is out of scope. It is not visible from outside the function.

# Compound Statements and Scope

The interior of a compound statement is a separate scope. (A compound statement is a sequence of statements enclosed between curly brackets.) You can declare a variable at any point inside a compound statement; the variable is visible from the point where it is declared until the end of the compound statement. The scope in which a compound statement occurs is called the compound statement's *enclosing scope*. Variables declared in the enclosing scope are visible inside a compound statement, but variables declared in the compound statement are *not* visible in the enclosing scope:

```
void someFunction()
{
 int a = 7;
 {
 int b = 2;
 int c;
 c = a * b; // OK, a is visible inside the compound statement
 }
 int d = 2 * c; // WRONG, c is not visible at this point
}
```

Compiling a program that contains the preceding code fragment results in a compiler error:

```
someFunction.c:12: error: 'c' undeclared (first use in this function)
someFunction.c:12: error: (Each undeclared identifier is reported only
someFunction.c:12: error: once for each function it appears in.)
```

If you declare a variable in a compound statement that has the same name as a variable in the enclosing scope, the inside variable hides the variable in the enclosing scope for the duration of the inside variable's scope: