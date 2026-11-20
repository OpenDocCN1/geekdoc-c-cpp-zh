```
<< endl << "value = " << value;
result = incr10(5);
cout << endl << "incr10(5) = " << result // Increment a literal
<< endl << "5 = " << 5;
cout << endl;
return 0;
}
```

```
// Function to increment a variable by 10
int incr10(int&& num) // Function with rvalue reference argument
{
cout << endl << "Value received = " << num;
num += 10;
return num; // Return the incremented value
}
```

Compiling and executing this produces the output:

```
Value received = 9
incr10(value+num) = 19
Value = 6
Value received = 5
incr10(5) = 15
5 = 5
```

# How It Works

The incr10() function now has an rvalue reference parameter type. In main(), you call the function with the expression value+num as the argument. The output shows that the function returns the value of the expression incremented by 10. Of course, you saw earlier that if you try to pass an expression as the argument for an lvalue reference parameter, the compiler will not allow it.

Next, you pass the literal, 5, as the argument, and again, the value returned shows the incrementing works. The output also shows that the literal 5 has not been changed, but why not? The argument in this case is an expression consisting of just the literal 5. The expression has the value 5 when it is evaluated, and this is stored in a temporary location that is referenced by the function parameter.

If you uncomment the statements at the beginning of main(), the code will not compile. A function that has an rvalue reference parameter can only be called with an argument that is an rvalue. Because num and value are lvalues, the compiler flags the statements that pass these as arguments to incr10() as errors.

While this example shows that you can pass an expression as the argument corresponding to an rvalue reference, and that within the function the temporary location holding the value of the expression can be accessed and changed, this serves no purpose in this context. You will see when we get to look into defining classes that in some circumstances, rvalue reference parameters offer significant advantages.