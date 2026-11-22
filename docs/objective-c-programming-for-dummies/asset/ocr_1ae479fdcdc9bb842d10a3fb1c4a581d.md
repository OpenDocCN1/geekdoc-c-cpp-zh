And because the type of `BOOL` is actually `char`, it does not behave in the same way as a `bool` in C (I'll leave exactly why as an exercise for you).

Sometimes programmers actually assign value to the `BOOL`, and that can get you into trouble. To avoid that problem, assign only `YES` or `NO` to an Objective-C `BOOL`.

Several operators return a Boolean type, and I give you a list of them shortly. Of course, determining whether something is true or false is kind of pointless, unless you can do something based on that information, and that is where the `if` statement comes into play.

Take a look at how `if` statements, logical and equality operators, and Boolean types work to enable you to implement logic into your program:

+   1. Start with an empty `main` function and enter the following code:

```
```objective-c
int a = 5;
int b = 6;

if (a == b) NSLog(@"a is equal to b");
if (a != b) NSLog(@"a is not equal to b");
if (a > b) NSLog(@"a is greater than b");
if (a < b) NSLog(@"a is less than b");
if (a >= b) NSLog(@"a is greater than or equal to b");
if (a <= b) NSLog(@"a is less than or equal to b");

if (!(a == b)) NSLog(@"a is NOT (equal to b)");
if ((a == b) || (a == -- b)) NSLog(@"a is equal to b, or a is equal to b");
if ((a <= b) && (a < ++ b)) NSLog(@"a is less than or equal to b, and a is less than ++b");

if (a == b) NSLog(@"a is equal to b");

if (a == b) {
    NSLog(@"a is equal to b");
}
else {
    NSLog(@"a is not equal to b");
}

BOOL z = (a == b);
if (!z) NSLog(@"a is NOT (equal to b)");
BOOL y = (a > b);
if (y == YES) NSLog(@"a is NOT (greater than b)");
```
```