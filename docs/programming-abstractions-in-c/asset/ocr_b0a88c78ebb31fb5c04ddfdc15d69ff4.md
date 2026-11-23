Your implementation should allow functions to be combined and nested just as they can be in a programming language. For example, if your interpreter defines the functions `sqrt`, `sin`, and `cos`, your program should be able to produce the following sample run:

```
Interpreter
>> sqrt(2)
1.41421
>> sqrt( sqrt( sqrt(256) ))
2
>> cos(0)
1
>> PI = 3.14159265358
3.14159
>> sin(PI / 2)
>> sin( PI / 6)
0.5
>> x = 5
5
>> y = 12
12
>> sqrt( x * x + y * y )
13
```

4. In mathematics, there are several common procedures that require you to replace all instances of a variable in a formula with some other variable. Working entirely as a client of the `exp.h` interface, write a function

```
Expression *changeVariable(Expression *exp,
string oldName,
string newName);
```

that returns a new expression which is the same as `exp` except that every occurrence of the identifier `oldName` is replaced with `newName`. For example, if `exp` is the expression

![](bbox=[0.53, 0.625, 0.67, 0.73])

calling

```
Expression *newExp = changeVariable(exp, "x", "y");
```

will assign the following expression tree to `newExp`: