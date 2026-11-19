```
int addAnInteger (int a, int b = 1)
{ return a+b; }
```

The same code fragment can be used for the calling function, and it will provide results which are identical to those in the previous example, as shown below.

```
int main ()
{ int a, b, c;
a = addAnInteger(b); // select function with one parameter
c = addAnInteger (a, b); // select function with two parameters
return 0;
}
```

If we use the structured programming organization, using the prototype function definition in the top position, the entire program would be written as follows.

```
int addAnInteger (int, int = 1);
main ()
{ int a, b, c;
a = addAnInteger(b); // select function with one parameter
c = addAnInteger (a, b); // select function with two parameters
}
int addAnInteger (int a, int b)
{ return a+b; }
```

In the programmed example above, you will notice that the function prototype contains the default value for the second parameter without a variable name specified. However, the full function definition does not contain the specification of the default value.

There is a fine point regarding default values for parameters, and it imposes a limitation on the feature. It is that only the rightmost parameters in the actual parameter list can be defaulted. This is more restrictive than some other languages in which the defaulted actual parameters are represented by immediately successive comma-separated operators