+   2. Click the Run button on the Project Window toolbar to build and run the application.

You see the following in the Debugger Console:

```
a is not equal to b
a is less than b
a is less than or equal to b
a is NOT (equal to b)
a is equal to b or a is equal to -b
a is less than or equal to b, and a is less than +b
a is not equal to b
a is NOT (equal to b)
a is NOT (greater than b)
```

Now go through it in detail:

The first line of code

```
if (a == b) NSLog(@"a is equal to b");
```

simply says if a is equal to b, execute the NSLog statement. If not, do nothing. This is what happened — nothing. (Remember, == is the equality operator — the two equal signs are not misprints.)

The if keyword is used to execute a statement or block (I explain what a block is momentarily) only if a condition is true. Its form is

```
if (condition) statement
```

condition is an expression that is evaluated. If the result of the valuation is true, statement is executed. If it is false, statement is ignored, and the program chugs merrily along.

The next statement

```
if (a != b) NSLog(@"a is not equal to b");
```

says that if a is not equal to b (!= is the not equal operator), execute the NSLog function, which is what happens as you can see:

```
a is not equal to b
```

The code continues chugging along, exercising each relational and logical operator in turn until something else interesting pops up:

```
if (a == b) NSLog(@"a is equal to b");
else NSLog(@"a is not equal to b");
```

Previously, if the evaluation of a compare were false, the execution bypassed the next statement and continued. In this case, the else says,