```
{ int counter = 0, product = 1, nr = 10;
cout << "The program will terminate normally after " << endl
<< "the sum of the integers is greater than 100" << endl
<< "or the counter of the while clause is greater than 10."
<< endl;
while (counter < nr) {
++counter;
product *= counter;
if ( product > 100) break;
}
cout << "Product is " << product << " with count " << counter
<< endl;
return 0;
}
```

The final line of output from this program will be

**Product is 120 with count 5**

The continue and break statements are very useful in resolving problems of program flow within while and for loops. However, they are controlling the continued execution of the loop from within the scope of the loop itself, instead of from the conditional clause of the loop header. Accordingly, they should be used carefully within loops, if at all.

Very often, redesign of an iterative loop and its header will allow us to program the loop more cleanly without the use of the continue and break statements.

There is an additional feature of the break statement that it may take the name of a target label as an operand. The usage of this feature is strongly discouraged because it functions exactly like a goto statement, creating unstructured, loop-oriented programs which can become very difficult to maintain.