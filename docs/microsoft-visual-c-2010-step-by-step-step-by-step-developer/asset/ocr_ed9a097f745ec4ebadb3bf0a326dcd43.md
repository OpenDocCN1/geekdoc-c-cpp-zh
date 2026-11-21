the program in which that variable is usable. Scope applies to methods as well as variables.
The scope of an identifier (of a variable or method) is linked to the location of the declaration
that introduces the identifier in the program, as you’ll now learn.

# Defining Local Scope

The opening and closing braces that form the body of a method define a scope. Any vari-
ables you declare inside the body of a method are scoped to that method; they disappear
when the method ends and can be accessed only by code running in that method. These
variables are called local variables because they are local to the method in which they
are declared; they are not in scope in any other method. This arrangement means that you can-
not use local variables to share information between methods. Consider this example:

```
class Example
{
    void firstMethod()
    {
        int myVar;
        ...
    }
    void anotherMethod()
    {
        myVar = 42; // error - variable not in scope
        ...
    }
}
```

This code fails to compile because anotherMethod is trying to use the variable myVar, which
is not in scope. The variable myVar is available only to statements in firstMethod and that
occur after the line of code that declares myVar.

# Defining Class Scope

The opening and closing braces that form the body of a class also create a scope. Any vari-
ables you declare inside the body of a class (but not inside a method) are scoped to that
class. The proper C# name for the variables defined by a class is a field. In contrast with local
variables, you can use fields to share information between methods. Here is an example:

```
class Example
{
    void firstMethod()
    {
        myField = 42; // ok
        ...
    }
}
```