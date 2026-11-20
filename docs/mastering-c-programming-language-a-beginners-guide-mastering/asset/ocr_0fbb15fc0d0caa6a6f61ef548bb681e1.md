When a function is invoked, it performs the following tasks:

All actual arguments (those provided by the caller) are assessed. There is no implied sequence in which these arguments are processed, but before entering the function, all arguments are evaluated and all side effects are finished.

In the expression list, each formal argument is initialized with its real matching parameter. (In the body of a function, a formal argument is one that is defined in the function header and utilized). Conversions are executed as initialized, with both standard and user-defined conversions used to transform the actual input to the right type. The following code illustrates the initialization process conceptually:

# Syntax:

```
void Func (int a) ; // Function
prototype
...
Func (4) ;
```

# Example:

```
void func( long paral, double para2 ) ;

int main()
{
    long b = 2;
    double c = 4;

    // func call with actual arguments
    func( b, c );
}
```