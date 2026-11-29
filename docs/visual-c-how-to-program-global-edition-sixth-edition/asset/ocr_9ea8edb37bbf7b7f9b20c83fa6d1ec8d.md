```
15             Console.WriteLine(); // skip a line
16
17             // demonstrate prefix increment operator
18             c = 5; // assign 5 to c
19             Console.WriteLine( "{0} before preincrement: {1}", // displays 5
20                 c, Console.WriteLine( "{0} preincrementing c: {1}", // displays 6
21                 ++c ); // preincrementing c: {1} // displays 6
22             Console.WriteLine( "{0} after preincrement: {1}", // displays 6
23                 c );
23             }
```

```
c before postincrement: 5
c after postincrement: 6
c before preincrement: 5
c after preincrement: 6
```

# Fig. 5.16 | Prefix-increment and postfix-increment operators. (Part 2 of 2.)

Line 10 initializes the variable c to 5, and line 11 outputs c’s initial value. Line 12 outputs the value of the expression c++. This expression postincrements the variable c, so c’s original value (5) is output, then c’s value is incremented (to 6). Thus, line 12 outputs c’s initial value (5) again. Line 13 outputs c’s new value (6) to prove that the variable’s value was indeed incremented in line 12.

Line 18 resets c’s value to 5, and line 19 outputs c’s value. Line 20 outputs the value of the expression ++c. This expression preincrements c, so its value is incremented; then the new value (6) is output. Line 21 outputs c’s value again to show that the value of c is still 6 after line 20 executes.

# 5.13.2 Simplifying Increment Statements

The arithmetic compound assignment operators and the increment and decrement operators can be used to simplify statements. For example, the three assignment statements in Fig. 5.13 (lines 24, 28 and 32)

```
passes = passes + 1;
failures = failures + 1;
studentCounter = studentCounter + 1;
```

can be written more concisely with compound assignment operators as

```
passes += 1;
failures += 1;
studentCounter += 1;
```

and even more concisely with prefix-increment operators as

```
++passes;
++failures;
++studentCounter;
```