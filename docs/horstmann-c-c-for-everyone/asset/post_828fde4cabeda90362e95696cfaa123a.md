
20. Consider the following function that computes compound interest for an account with an initial balance of $10,000 and an interest rate of 5 percent:
double balance(int years) { return 10000 * pow(1.05, years); }
How do you make this function more reusable?

21. The comment explains what the following loop does. Use a function instead.
// Counts the number of spaces
int spaces = 0;
for (int i = 0; i < input.length(); i++)
{
    if (input.substr(i, 1) == " ") { spaces++; }
}
}

22. In Self Check 21, you were asked to implement a function that counts spaces. How can you generalize it so that it can count any character? Why would you want to do this?

Practice It Now you can try these exercises at the end of the chapter: R5.7, P5.23.

## 5.7 Problem Solving: Stepwise Refinement

Use the process of stepwise refinement to decompose complex tasks into simpler ones.

One of the most powerful strategies for problem solving is the process of stepwise refinement. To solve a difficult task, break it down into simpler tasks. Then keep breaking down the simpler tasks into even simpler ones, until you are left with tasks that you know how to solve.

![](img/a735f9b626e35f219906b2e4385b73b7_237_0.png)

A production process is broken down into sequences of assembly steps.

Here is an application of this process to a problem of everyday life. You get up in the morning and simply must get coffee. How do you get coffee? You see whether you can get someone else, such as your mother or mate, to bring you some. If that fails, you must make coffee. How do you make coffee? If there is instant coffee available, you can make instant coffee. How do you make coffee? Simply boil water and mix the boiling water with the instant coffee. How do you boil water? If there is a microwave, then you fill a cup with water, place it in the microwave and heat it for three minutes. Otherwise, you fill a kettle with water and heat it on the stove until the water comes to a boil. On the other hand, if you don't have instant coffee, you must brew coffee. How do you brew coffee? You add water to the coffee maker, put in a filter, grind coffee, put the coffee in the filter, and turn the coffee maker on. How do you grind coffee? You add coffee beans to the coffee grinder and push the button for 60 seconds.

Figure 5 shows a flowchart view of the coffee-making solution. Refinements are shown as expanding boxes. In C++, you implement a refinement as a function. For example, a function brew_coffee would call grind_coffee, and it would be called from a function make_coffee.

Let us apply the process of stepwise refinement to a programming problem.

![](img/a735f9b626e35f219906b2e4385b73b7_238_0.png)

### Figure 5 Flowchart of Coffee-Making Solution

When printing a check, it is customary to write the check amount both as a number (“$274.15”) and as a text string (“two hundred seventy four dollars and 15 cents”). Doing so reduces the recipient’s temptation to add a few digits in front of the amount.

![](img/a735f9b626e35f219906b2e4385b73b7_238_1.png)

For a human, this isn’t particularly difficult, but how can a computer do this? There is no built-in function that turns 274 into “two hundred seventy four”. We need to program this function. Here is the description of the function we want to write:

/**
* Turns a number into its English name.
* @param number a positive integer < 1,000
* @return the name of number (e.g., “two hundred seventy four”)
*/
string int_name(int number)

When you discover that you need a function, write a description of the parameter variables and return values.

How can this function do its job? Let's look at a simple case first. If the number is between 1 and 9, we need to compute "one" ... "nine". In fact, we need the same computation again for the hundreds (two hundred). Using the stepwise decomposition process, we design another function for this simpler task. Again, rather than implementing the function, we first write the comment:

/**
 * Turns a digit into its English name.
 * @param digit an integer between 1 and 9
 * @return the name of digit ("one" ... "nine")
 */
string digit_name(int digit)

A function may require simpler functions to carry out its work.

This sounds simple enough to implement, using an if statement with nine branches. No further functions should be required for completing the digit_name function, so we will worry about the implementation later.

Numbers between 10 and 19 are special cases. Let's have a separate function teen_name that converts them into strings "eleven", "twelve", "thirteen", and so on:

/**
 * Turns a number between 10 and 19 into its English name.
 * @param number an integer between 10 and 19
 * @return the name of the number ("ten" ... "nineteen")
 */
string teen_name(int number)

Next, suppose that the number is between 20 and 99. Then we show the tens as "twenty", "thirty", ..., "ninety". For simplicity and consistency, put that computation into a separate function:

/**
 * Gives the name of the tens part of a number between 20 and 99.
 * @param number an integer between 20 and 99
 * @return the name of the tens part of the number ("twenty" ... "ninety")
 */
string tens_name(int number)

Now suppose the number is at least 20 and at most 99. If the number is evenly divisible by 10, we use tens_name, and we are done. Otherwise, we print the tens with tens_name and the ones with digit_name. If the number is between 100 and 999, then we show a digit, the word "hundred", and the remainder as described previously.

Here is the pseudocode of the algorithm:

```
part = number (The part that still needs to be converted
name = "" (The name of the number)

If part > 100
    name = name of hundreds in part + "hundred"
    Remove hundreds from part.

If part > 20
    Append tens_name(part) to name.
    Remove tens from part.
Else if part > 10
    Append teen_name(part) to name.
    part = 0
```

If (part > 0)
Append digit_name(part) to name.

This pseudocode has a number of important improvements over the verbal description. It shows how to arrange the tests, starting with the comparisons against the larger numbers, and it shows how the smaller number is subsequently processed in further if statements.

On the other hand, this pseudocode is vague about the actual conversion of the pieces, just referring to “name of hundreds” and the like. Furthermore, we were vague about spaces. As it stands, the code would produce strings with no spaces, twohundredseventyfour, for example. Compared to the complexity of the main problem, one would hope that spaces are a minor issue. It is best not to muddy the pseudocode with minor details.

Now turn the pseudocode into real code. The last three cases are easy, because helper functions are already developed for them:

```
if (part >= 20)
{
   name = name + " " + tens_name(part);
   part = part % 10;
}
else if (part >= 10)
{
   name = name + " " + teen_name(part);
   part = 0;
}
if (part > 0)
{
   name = name + " " + digit_name(part);
}
```

Finally, let us tackle the case of numbers between 100 and 999. Because part < 1000, part / 100 is a single digit, and we obtain its name by calling digit_name. Then we add the “hundred” suffix:

```
if (part >= 100)
{
   name = digit_name(part / 100) + " hundred";
   part = part % 100;
}
```

Now you have seen all the important building blocks for the int_name function. Here is the complete program:

### ch05/intname.cpp

```
#include <iostream>
#include <string>
using namespace std;
/**
Turns a digit into its English name.
@param digit an integer between 1 and 9
@return the name of digit ("one" ... "nine")
*/
string digit_name(int digit)
{
13 if (digit == 1) return "one";
14 if (digit == 2) return "two";
15 if (digit == 3) return "three";
16 if (digit == 4) return "four";
17 if (digit == 5) return "five";
18 if (digit == 6) return "six";
19 if (digit == 7) return "seven";
20 if (digit == 8) return "eight";
21 if (digit == 9) return "nine";
22 return "";
23 }
```

```
24 /**
25 * Turns a number between 10 and 19 into its English name.
26 *
27 * @param number an integer between 10 and 19
28 * @return the name of the given number ("ten" ... "nineteen")
29 */
30 string teen_name(int number)
31 {
32 if (number == 10) return "ten";
33 if (number == 11) return "eleven";
34 if (number == 12) return "twelve";
35 if (number == 13) return "thirteen";
36 if (number == 14) return "fourteen";
37 if (number == 15) return "fifteen";
38 if (number == 16) return "sixteen";
39 if (number == 17) return "seventeen";
40 if (number == 18) return "eighteen";
41 if (number == 19) return "nineteen";
42 return "";
43 }
```

```
45 /**
46 * Gives the name of the tens part of a number between 20 and 99.
47 *
48 * @param number an integer between 20 and 99
49 * @return the name of the tens part of the number ("twenty" ... "ninety")
50 */
51 string tens_name(int number)
52 {
53 if (number >= 90) return "ninety";
54 if (number >= 80) return "eighty";
55 if (number >= 70) return "seventy";
56 if (number >= 60) return "sixty";
57 if (number >= 50) return "fifty";
58 if (number >= 40) return "forty";
59 if (number >= 30) return "thirty";
60 if (number >= 20) return "twenty";
61 return "";
62 }
```

```
63 /**
64 * Turns a number into its English name.
65 *
66 * @param number a positive integer < 1,000
67 * @return the name of the number (e.g. "two hundred seventy four")
68 */
69 string int_name(int number)
70 {
71 int part = number; // The part that still needs to be converted
72 string name; // The return value
