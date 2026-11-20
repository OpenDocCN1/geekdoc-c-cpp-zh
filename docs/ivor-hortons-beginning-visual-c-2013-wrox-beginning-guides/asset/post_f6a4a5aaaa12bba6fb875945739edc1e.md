
You can see that the relationship between the nested ifs and the output statement is much easier to follow because of the indentation applied to each.

A typical output from this example is:

```
Enter a letter: T
You entered a capital letter.
```

You could easily arrange to change uppercase to lowercase by adding just one extra statement to the if, checking for uppercase:

```
if(letter >= 'A')         // Test for 'A' or larger
    if(letter <= 'Z')     // Test for 'Z' or smaller
    {
        cout << endl
            << "You entered a capital letter."
            << endl;
        letter += 'a' - 'A'; // Convert to lowercase
    }
return 0;
}
```

The statement for converting from uppercase to lowercase increments the letter variable by the value 'a' - 'A'. It works because the ASCII codes for 'a' to 'z' and 'A' to 'Z' are two groups of consecutive numerical codes, decimal 65 to 90 and 97 to 122, respectively, so the expression 'a' - 'A' represents the value to be added to an uppercase letter to get the equivalent lowercase letter and corresponds to 97-65, which is 32. Thus, if you add 32 to the code value for 'K', which is 75, you get 107, which is the code value for 'k'.

You could equally use the equivalent ASCII values for the letters here, but by using the letters you've ensured that this code would work on computers where the characters were not ASCII, as long as both the upper- and lowercase sets are represented by a contiguous sequence of numeric values.

There is a standard library function to convert letters to uppercase, so you don't normally need to program this yourself. It has the name toupper() and appears in the ctype standard header file. You will see more about standard library facilities when you get to look at how functions are written.

## The Extended if Statement

The if statement that you have been using so far executes a statement if the condition specified returns true. Program execution then continues with the next statement in sequence. You also have a version of the if that allows one statement to be executed if the condition returns true, and a different statement to be executed if the condition returns false. Execution then continues with the next statement in sequence. As you saw in Chapter 2, a block of statements can always replace a single statement, so this also applies to these ifs.

## TRY IT OUT Extending the if

Here's an example if example:

```
// Ex3_02.cpp
// Using the extended if
#include <iostream>
using std::cin;
using std::cout;
using std::endl;
int main()
{
   long number {};   // Store input here
   cout << endl
      << "Enter an integer number less than 2 billion: ";
   cin >> number;
   if(number % 2L)      // Test remainder after division by 2
      cout << endl
         << "Your number is odd." << endl;  // Here if remainder 1
   else
      cout << endl      // Here if remainder 0
         << "Your number is even." << endl;
   return 0;
}
```

Typical output from this program is:

```
Enter an integer less than 2 billion: 123456
Your number is even.
```

## How It Works

After reading the input value into number, the value is tested by taking the remainder after division by two (using the remainder operator % that you saw in the previous chapter) and using that as the condition for the if. In this case, the condition of the if statement returns an integer, not a boolean. The if statement interprets a non-zero value returned by the condition as true, and interprets zero as false. In other words, the condition expression for the if statement

```
(number % 2L)
```

is equivalent to

```
(number % 2L == 0)
```

If the remainder is 1, the condition is true, and the statement immediately following the if is executed. If the remainder is 0, the condition is false, and the statement following the else keyword is executed. It's obvious here what the if expression is doing, but with more complicated expressions it's better to add the extra few characters needed for the comparison with zero to ensure that the code is easily understood.

NOTE The condition in an `if` statement can be an expression that results in a value of any of the fundamental data types that you saw in Chapter 2. When the conditional expression evaluates to a numerical value, the compiler inserts an automatic conversion of the value to type `bool`. Casting a non-zero value to type `bool` results in `true`, and casting a zero value results in `false`. The remainder from the division of an integer by two can only be one or zero. After either outcome, the return statement is executed to end the program.

NOTE The `else` keyword is written without a semicolon, similar to the `if` part of the statement. Again, indentation is used as a visible indicator of the relationship between various statements. You can clearly see which statement is executed for a `true` or non-zero result, and which for a `false` or zero result. You should always indent the statements in your programs to show their logical structure.

The `if-else` combination provides a choice between two options. The general logic of the `if-else` is shown in Figure 3-2.

The arrows in the diagram indicate the sequence in which statements are executed, depending on whether the `if` condition returns `true` or `false`.

## Nested if-else Statements

As you have seen, you can nest `if` statements within `if` statements. You can also nest `if-else` statements within `if`s, `ifs` within `if-else` statements, and `if-else` statements within `if-else` statements. This provides considerable room for confusion, so let’s take a look at a few examples. The following is an example of an `if-else` nested within an `if`:

```
if('y' == coffee)
    if('y' == donuts)
        cout << "We have coffee and donuts.";
    else
        cout << "We have coffee, but not donuts";
```

The test for `donuts` is executed only if the result of the test for `coffee` returns `true`, so the messages reflect the correct situation in each case; however, it is easy to get this confused. If you write much the same thing with incorrect indentation, you can be trapped into the wrong conclusion:

![](img/a15a882028969bf2beb78a417e3d0eec_137_0.png)

```
if('y' == coffee)
    if('y' == donuts)
        cout << "We have coffee and donuts.";
else
    cout << "We have no coffee..."; // This else is indented incorrectly
                                        // Wrong!
```

The mistake is easy to see here, but with more complicated if structures you need to keep in mind the rule about if owns which else.

**NOTE** An else always belongs to the nearest preceding if that is not already spoken for by another else.

Whenever things look a bit complicated, you can apply this rule to sort things out. When you are writing your own programs you can always use braces to make the situation clearer. It isn't essential but it's a good idea to write the last example as follows:

```
if('y' == coffee)
{
    if('y' == donuts)
        cout << "We have coffee and donuts.";
    else
        cout << "We have coffee, but not donuts";
}
```

and it should be absolutely clear. Now that you know the rules, understanding the case of an if nested within an if-else becomes easy:

```
if('y' == coffee)
{
    if('y' == donuts)
        cout << "We have coffee and donuts.";
}
else
    if('y' == tea)
        cout << "We have tea, but not coffee";
```

Here, the braces are essential. If you leave them out, the else would belong to the second if, which is looking for donuts. In this kind of situation, it is easy to forget to include the braces and create an error that may be hard to find. A program with this kind of error compiles fine and even produces the right results some of the time.

If you removed the braces in this example, you get the correct results only as long as coffee and donuts are both set to 'y' so that the if('y' == tea) check wouldn't be executed.

if-else statements nested in if-else statements can get very messy, even with just one level of nesting:

```
if('y' == coffee)
    if('y' == donuts)
        cout << "We have coffee and donuts.";
```
