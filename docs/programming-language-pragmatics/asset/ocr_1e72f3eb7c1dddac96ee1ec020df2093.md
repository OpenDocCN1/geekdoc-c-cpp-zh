as appropriate. On a 32-bit machine, put (37) will print the string "37" in an 11-column field (with nine leading blanks) in base-10 notation. Put (37, 4) will print "37" in a four-column field (two leading blanks), and put (37, 4, 8) will print "45" (37 = 458) in a four-column field.

Because the default_width and default_base variables are part of the text_IO interface, the programmer can change them if desired. When using default values in calls with missing actuals, the compiler loads the defaults from the variables of the package. As noted in Section C-8.7.3, there are overloaded instances of put for all the built-in types. In fact, there are two overloaded instances of put for every type, one of which has an additional first parameter that specifies the output file type to which to write a value. It should be emphasized that there is nothing special about I/O as far as default parameters are concerned: defaults can be used in any subroutine declaration. In addition to Ada, default parameters appear in C++, C#, Common Lisp, Fortran 90, and Python.

# Named Parameters

In all of our discussions so far we have been assuming that parameters are positional: the first actual parameter corresponds to the first formal parameter, the second actual to the second formal, and so on. In some languages, including Ada, C#, Common Lisp, Fortran 90, Python, and Swift, this need not be the case. These languages allow parameters to be named. Named parameters (also called keyword parameters) are particularly useful in conjunction with default parameters. Positional notation allows us to write put (37, 4) to print "37" in a four-column field, but it does not allow us to print in octal in a field of default width: any call (with positional notation) that specifies a base must also specify a width, explicitly, because the width parameter precedes the base in put's parameter list. Named parameters provide the Ada programmer with a way around this problem:

EXAMPLE 9.25 Named parameters in Ada

```
`put (item => 37, base => 8);`
```

Because the parameters are named, their order does not matter; we can also write

```
`put (base => 8, item => 37);`
```

We can even mix the two approaches, using positional notation for the first few parameters, and names for all the rest:

```
`put (37, base => 8);`
```

In addition to allowing parameters to be specified in arbitrary order, omitting any intermediate default parameters for which special values are not required,

4 The real situation is actually a bit more complicated: The put routine for integers is nested inside integer_10, a generic package that is in turn inside of text_IO. The programmer must instantiate a separate version of the integer_10 package for each variety (size) of integer type.