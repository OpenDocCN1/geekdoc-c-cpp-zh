always evaluates this expression first. If there is not a type mismatch, Processing then assigns the resulting value to the variable on the left-hand side.

Save the MoreAssigning program. We will continue working with it in the next section.

# Being Careful with Integer Division

Select File > Save As and resave the MoreAssigning program as Division.

![](bbox=[0.43, 0.21, 0.56, 0.25])

Earlier in this chapter, the use of parentheses was recommended whenever an expression contains two or more arithmetic operations, both for clarity and to remove the need to rely solely upon the rules for the order of operations. Thus, you may have wondered whether we should have added parentheses to the assignment statement in our current program for the purpose of improving readability. Specifically, in order to clarify that we are using three-fourths of the canvas width as the side length of our square, we might try inserting parentheses, as in the following:

```
int side;
side = width * (3 / 4);
rect(0, 0, side, side);
println(side);
```

However, if we make this change, then when we run this program, we now see no square on the canvas:

![](bbox=[0.43, 0.56, 0.55, 0.65])

We also see that the side length of our square displayed in the console is now zero:

0

Having a side length of zero certainly explains the absence of the square on the canvas. However, why is zero our resulting side length?

The rules governing the order in which arithmetic operations are performed specify that parentheses have a higher priority than multiplication. Thus, when we add parentheses to the expression

```
side = width * (3 / 4);
```

the division operation contained within the parentheses will now be performed before the multiplication.