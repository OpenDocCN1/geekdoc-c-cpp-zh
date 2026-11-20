> **Note**
> 
> Functions are not required to have any arguments or to return a value. Functions that do not return a value are typed void:
> 
> `void FunctionThatReturnsNothing( int arg1 )`
> 
> You may omit the return statement from a function that does not return a value.
> 
> Functions that don't take any arguments are indicated by using empty parentheses for the argument list:
> 
> `int FunctionWithNoArguments()`

Functions are sometimes executed solely for their side effects. This function prints out the sales tax, but changes nothing in the program's state:

```
void printSalesTax ( float purchasePrice, float taxRate )
{
    float tax = purchasePrice * taxRate;
    printf( "The sales tax is: %f.2\n", tax );
}
```

C functions are call by value. When a function is called, the expressions in the argument list of the calling statement are evaluated and their values are passed to the function. A function cannot directly change the value of any of the variables in the calling context. This function has no effect on anything in the calling context:

```
void salesTax( float purchasePrice, float taxRate, float carSalesTax )
{
    // Changes the local variable calculateTax but not the value of
    // the variable in the calling context
    carSalesTax = purchasePrice * taxRate;
    return;
}
```

To change the value of a variable in the calling context, you must pass a pointer to the variable and use that pointer to manipulate the variable's value:

```
void salesTax( float purchasePrice, float taxRate, float *carSalesTax)
{
    *carSalesTax = purchasePrice * taxRate; // this will work
    return;
}
```

> **Note**
> 
> The preceding example is still call by value. The value of a pointer to a variable in the calling context is passed to the function. The function then uses that pointer (which it doesn't alter) to set the value of the variable it points to.