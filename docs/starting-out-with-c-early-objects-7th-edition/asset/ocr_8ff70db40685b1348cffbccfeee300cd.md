It is important to realize the difference between constant variables created with the key word const and constants created with the #define directive. Constants created with #define are literal values. They have a data type and a specific storage location in memory. They are like regular variables in every way except that you cannot change their value while the program is running. Constants created with the #define directive, however, are not variables at all, but text substitutions. Every place that the named constant in your source code is removed and the value of the constant is written in its place when it is sent to the compiler.

Be careful not to put a semicolon at the end of a #define directive. If you used a semicolon it would actually become part of the value of the constant. If the #define directive in line 7 of Program 3-12 had read like this,

```
float PI = 3.14159;
```

the mathematical statement

```
area = PI * pow(radius, 2);
```

would have been modified to read

```
area = 3.14159 * pow(radius, 2);
```

Because of the semicolon, the preprocessor would have created a syntax error in the statement and the compiler would have given an error message when trying to process this statement.

![](bbox=[0.05, 0.85, 0.1, 0.9])

NOTE: #define directives are intended for the preprocessor and C++ statements are