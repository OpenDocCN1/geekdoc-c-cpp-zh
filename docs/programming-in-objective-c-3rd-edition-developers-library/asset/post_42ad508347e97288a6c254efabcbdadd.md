
## Allocating and Returning Objects from Methods

We noted that the add: method changes the value of the object that is receiving the message. Let's create a new version of add: that will instead make a new fraction to store the result of the addition. In this case, we need to return the new Fraction to the message sender. Here is the definition for the new add: method:

```
-(Fraction *) add: (Fraction *) f
{
    // To add two fractions:
    // a/b + c/d = ((a*d) + (b*c)) / (b * d)

    // result will store the result of the addition
    Fraction *result = [[Fraction alloc] init];

    result.numerator = numerator * f.denominator +
                       denominator * f.numerator;
    result.denominator = denominator * f.denominator;

    [result reduce];

    return result;
}
```

The first line of your method definition is this:

```
-(Fraction *) add: (Fraction *) f
```

It says that your add: method will return a Fraction object and that it will take one as its argument as well. The argument will be added to the receiver of the message, which is also a Fraction.

The method allocates and initializes a new Fraction object called result to store the result of the addition.

The method performs the addition as before, assigning the resulting numerator and denominator to your newly allocated Fraction object result. After reducing the result, you return its value to the sender with the return statement. Note that this time we don't want to reduce the receiver, since we're not changing it. Instead we want to reduce result, which is why the message is sent to that object this time around.

Realize that the memory occupied by the Fraction result that is allocated inside the add: method is returned and does not get released. You can't release it from the add: method because the invoker of the method needs that object. Therefore, it is imperative that the user of this method know that the object being returned is a new instance and must be subsequently released. This can be communicated through suitable documentation that is made available to users of the class.

> Note
> The autorelease pool can be used to advantage here to mark the Fraction object for later release. You’ll see how to do that in Chapter 15, “Numbers, Strings, and Collections,” and in Chapter 17, “Memory Management.”

## Program 7.5 Test File main.m

```
#import "Fraction.h"

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *aFraction = [[Fraction alloc] init];
    Fraction *bFraction = [[Fraction alloc] init];
    Fraction *resultFraction;

    [aFraction setTo: 1 over: 4]; // set 1st fraction to 1/4
    [bFraction setTo: 1 over: 2]; // set 2nd fraction to 1/2

    [aFraction print];
    NSLog (@"+");
    [bFraction print];
    NSLog (@"=");

    resultFraction = [aFraction add: bFraction];
    [resultFraction print];

    // This time giving the result directly to print
    // memory leakage here!
    [[aFraction add: bFraction] print];

    [aFraction release];
    [bFraction release];
    [resultFraction release];

    [pool drain];

    return 0;
}
```

## Program 7.5 Output

```
1/4
+
1/2
=
3/4
3/4
```

Some explanation is in order here. First, you define two Fractions—aFraction and bFraction—and set their values to 1/4 and 1/2, respectively. You also define a Fraction called resultFraction. This variable will store the result of your addition operation that follows.

The following line of code sends the add: message to aFraction, passing along the Fraction bFraction as its argument:

```
resultFraction = [aFraction add: bFraction];
```

Inside the method, a new Fraction object is allocated and the resulting addition is performed. The result that is stored in the Fraction object result is then returned by the method, where it is then stored in the variable resultFraction. You may have noticed that we never allocated (or initialized) a Fraction object inside main for resultFraction; that’s because the add: method allocated the object for us and then returned the reference to that object. That reference was then stored in resultFraction. So resultFraction ends up storing the reference to the Fraction object that we allocated in the add: method.

Note that you must be careful at the end of the program to release resultFraction, even though you didn’t allocate it yourself in main. The add: method allocated it, but it’s still your responsibility to clean it up.

The following message expression might look nice, but it actually creates a problem:

```
[[aFraction add: bFraction] print];
```

Because you take the Fraction that add: returns and send it a message to print, you have no way of subsequently releasing the Fraction object that add: created. This is an example of a memory leak. If you do this type of nested messaging many times in your program, you’ll end up accumulating storage for fractions whose memory will not be released. Each time, you would be adding, or leaking, just a little bit more memory that you could not directly recover.

One solution to the problem is to have the print: method return its receiver, which you could then release. But that seems a little roundabout. A better solution is to divide the nested messages into two separate messages, as was done earlier in the program.

Let’s take one last look at fractions in this chapter. For our example, let’s consider calculation of the following series:

![](img/5fde706c2403471710635b881cbb8ab4_161_0.png)

The sigma notation is shorthand for a summation. Its use here means to add the values of 1/2^i, where i varies from 1 to n. That is, add 1/2 + 1/4 + 1/8 ... . If you make the value of n large enough, the sum of this series should approach 1. Let's experiment with different values for n to see how close we get.

## Program 7.6 FractionTest.m

```
#import "Fraction.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    Fraction *sum = [[Fraction alloc] init];
    Fraction *sum2 = [[Fraction alloc] init];
    int i, n, pow2;

    [sum setTo: 0 over: 1]; // set 1st fraction to 0

    NSLog (@"Enter your value for n:");
    scanf ("%i", &n);

    pow2 = 2;
    for (i = 1; i <= n; ++i) {
        [aFraction setTo: 1 over: pow2];
        sum2 = [sum add: aFraction];
        [sum release]; // release previous sum
        sum = sum2;
        pow2 *= 2;
    }

    NSLog (@"After %i iterations, the sum is %g", n, [sum convertToNum]);
    [aFraction release];
    [sum release];

    [pool drain];
    return 0;
}
```

## Program 7.6 Output

```
Enter your value for n:
5
After 5 iterations, the sum is 0.96875
```

## Program 7.6 Output (Rerun)

```
Enter your value for n:
10
After 10 iterations, the sum is 0.999023
```

## Program 7.6 Output (Rerun)

```
Enter your value for n:
15
After 15 iterations, the sum is 0.999969
```

The Fraction sum is set to the value of 0 by setting its numerator to 0 and its denominator to 1 (what would happen if you set both its numerator and denominator to 0?). The program then prompts the user to enter a value for n and reads it using scanf. You then enter a for loop to calculate the sum of the series. First, you initialize the variable pow2 to 2. This variable is used to store the value of 2^i. Each time through the loop, its value is multiplied by 2.

The for loop starts at 1 and goes through n. Each time through the loop, you set aFraction for 1/pow2, or 1/2^1.

Let's look at the three key statements in the loop one at a time:

- 1. sum = [sum add: aFraction];
  This calls the add: method, passing the argument aFraction. Inside that method, aFraction is added with the receiver (sum), and the result is stored inside the fraction result that is allocated inside the method. The reference to the fraction that is returned by the add: method is stored inside the variable sum2 by the assignment statement. Make sure you understand this before you go on to the next step here.

- 2. [sum release];
  This releases the memory taken by the sum fraction. Originally, this was the fraction we allocated inside main when the program started execution. However, this variable is modified each time through the loop (by the statement that follows) to point to a different fraction: the one that the add: method returns.

- 3. sum = sum2;
  This takes the reference to the fraction that the add: method returned (which was the fraction we called result inside the add: method) and that we assigned to sum2 in #1 above, and simply copies it into sum. This is in preparation for the next iteration through the loop. At the end of this statement, sum and sum2 both point to the same fraction object, which is the one that the add: method allocated and returned.

When the for loop is completed, you display the final result as a decimal value using the convertToNum method. You have just two objects left to release: aFraction and your final Fraction object stored in sum. Program execution is then complete.

The output shows what happens when we ran the program three separate times on a MacBook Air. The first time, the sum of the series was calculated and the resulting value of 0.96875 was displayed. The third time, we ran the program with a value of 15 for n, which gave us a result very close to 1.
