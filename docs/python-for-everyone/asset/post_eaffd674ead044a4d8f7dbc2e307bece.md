
## Common Error 3.2

## Exact Comparison of Floating-Point Numbers

Floating-point numbers have only a limited precision, and calculations can introduce roundoff errors. You must take these inevitable roundoffs into account when comparing floating-point numbers. For example, the following code multiplies the square root of 2 by itself. Ideally, we expect to get the answer 2.

![](img/750b92790cdabe8df976962ba8bc905d_124_0.png)

Take limited precision into account when comparing floating-point numbers.

```
from math import sqrt
r = sqrt(2.0)
if r * r == 2.0 :
    print("sqrt(2.0) squared is 2.0")
else :
    print("sqrt(2.0) squared is not 2.0 but ", r * r)
```

This program displays

sqrt(2.0) squared is not 2.0 but 2.0000000000000004

It does not make sense in most circumstances to compare floating-point numbers exactly. Instead, we should test whether they are _close enough_. That is, the magnitude of their difference should be less than some threshold. Mathematically, we would write that x and y are close enough if

|x - y| < \epsilon

for a very small number, \(\epsilon\). \(\epsilon\) is the Greek letter epsilon, a letter used to denote a very small quantity. It is common to set \epsilon to 10^-14 when comparing floating-point numbers:

```
from math import sqrt
EPSILON = 1E-14
r = sqrt(2.0)
if abs(r * r - 2.0) < EPSILON :
    print("sqrt(2.0) squared is approximately 2.0")
```

## Special Topic 3.2

## Lexicographic Ordering of Strings

If two strings are not identical to each other, you still may want to know the relationship between them. Python's relational operators compare strings in "lexicographic" order. This ordering is very similar to the way in which words are sorted in a dictionary. If

string1 < string2

then the string string1 comes before the string string2 in the dictionary. For example, this is the case if string1 is "Harry", and string2 is "Hello". If

string1 > string2

then string1 comes after string2 in dictionary order. As you have seen in the preceding section, if

string1 = string2

then string1 and string2 are equal.

There are a few technical differences between the ordering in a dictionary and the lexicographic ordering in Python.

![](img/750b92790cdabe8df976962ba8bc905d_124_1.png)

To see which of two terms comes first in the dictionary, consider the first letter in which they differ.

The relational operators compare strings in lexicographic order.

In Python:
- All uppercase letters come before the lowercase letters. For example, "Z" comes before "a".
- The space character comes before all printable characters.
- Numbers come before letters.
- For the ordering of punctuation marks, see Appendix A.

When comparing two strings, you compare the first letters of each word, then the second letters, and so on, until one of the strings ends or you find the first letter pair that doesn't match.

If one of the strings ends, the longer string is considered the "larger" one. For example, compare "car" with "cart". The first three letters match, and we reach the end of the first string. Therefore "car" comes before "cart" in the lexicographic ordering.

When you reach a mismatch, the string containing the "larger" character is considered "larger". For example, let's compare "cart" with "cat". The first two letters match. Because t comes after r, the string "cat" comes after "cart" in the lexicographic ordering.

![](img/750b92790cdabe8df976962ba8bc905d_125_0.png)

## HOW TO 3.1 Implementing an if Statement

This How To walks you through the process of implementing an if statement.

**Problem Statement** The university bookstore has a Kilobyte Day sale every October 24, giving an 8 percent discount on all computer accessory purchases if the price is less than $128, and a 16 percent discount if the price is at least $128. Write a program that asks the cashier for the original price and then prints the discounted price.

### Step 1 Decide upon the branching condition.

In our sample problem, the obvious choice for the condition is:
original price < 128?

That is just fine, and we will use that condition in our solution.

But you could equally well come up with a correct solution if you choose the opposite condition: Is the original price at least $128? You might choose this condition if you put yourself into the position of a shopper who wants to know when the bigger discount applies.

![](img/750b92790cdabe8df976962ba8bc905d_125_1.png)

Sales discounts are often higher for expensive products. Use the if statement to implement such a decision.

### Step 2 Give pseudocode for the work that needs to be done when the condition is true.

In this step, you list the action or actions that are taken in the "positive" branch. The details depend on your problem. You may want to print a message, compute values, or even exit the program.

In our example, we need to apply an 8 percent discount:
discounted price = 0.92 x original price

### Step 3 Give pseudocode for the work (if any) that needs to be done when the condition is not true.

What do you want to do in the case that the condition of Step 1 is not satisfied? Sometimes, you want to do nothing at all. In that case, use an if statement without an else branch.

In our example, the condition tested whether the price was less than $128. If that condition is *not* true, the price is at least $128, so the higher discount of 16 percent applies to the sale:

```
discounted price = 0.84 x original price
```

### Step 4 Double-check relational operators.

First, be sure that the test goes in the right *direction*. It is a common error to confuse > and <.

Next, consider whether you should use the < operator or its close cousin, the <= operator.

What should happen if the original price is exactly $128? Reading the problem carefully, we find that the lower discount applies if the original price is *less than* $128, and the higher discount applies when it is *at least* $128. A price of $128 should therefore *not* fulfill our condition, and we must use < not <=

### Step 5 Remove duplication.

Check which actions are common to both branches, and move them outside.

In our example, we have two statements of the form

```
discounted price = __ x original price
```

They only differ in the discount rate. It is best to just set the rate in the branches, and to do the computation afterwards:

```
If original price < 128
    discount rate = 0.92
Else
    discount rate = 0.84
discounted price = discount rate x original price
```

### Step 6 Test both branches.

Formulate two test cases, one that fulfills the condition of the `if` statement, and one that does not. Ask yourself what should happen in each case. Then follow the pseudocode and act each of them out.

In our example, let us consider two scenarios for the original price: $100 and $200. We expect that the first price is discounted by $8, the second by $32.

When the original price is 100, then the condition 100 < 128 is true, and we get

```
discount rate = 0.92
discounted price = 0.92 x 100 = 92
```

When the original price is 200, then the condition 200 < 128 is false, and

```
discount rate = 0.84
discounted price = 0.84 x 200 = 168
```

In both cases, we get the expected answer.

### Step 7 Assemble the if statement in Python.

Type the skeleton

```
if :
else :
```

and fill it in, as shown in Syntax 3.1 on page 94. Omit the `else` branch if it is not needed.

In our example, the completed statement is

```
if originalPrice < 128 :
    discountRate = 0.92
else :
    discountRate = 0.84
discountedPrice = discountRate * originalPrice
```

```
#
# Compute the discount for a given purchase.
#
# Obtain the original price.
originalPrice = float(input("Original price before discount: "))
# Determine the discount rate.
if originalPrice < 128 :
    discountRate = 0.92
else :
    discountRate = 0.84
# Compute and print the discount.
discountedPrice = discountRate * originalPrice
print("Discounted price: %.2f" % discountedPrice)
```

## WORKED EXAMPLE 3.1 Extracting the Middle

![](img/750b92790cdabe8df976962ba8bc905d_127_0.png)

**Problem Statement** Your task is to extract a string containing the middle character from a given string. For example, if the string is "crate", the result is the string "a". However, if the string has an even number of letters, extract the middle two characters. If the string is "crates", the result is "at".

### Step 1 Decide on the branching condition.

We need to take different actions for strings of odd and even length. Therefore, the condition is

**Is the length of the string odd?**

In Python, you use the remainder of division by 2 to find out whether a value is even or odd. Then the test becomes

`len(string) % 2 == 1`

### Step 2 Give pseudocode for the work that needs to be done when the condition is true.

We need to find the position of the middle character. If the length is 5, the position is 2.

|c | r | a | t | e|
|---|---|---|---|---|
|0 | 1 | 2 | 3 | 4|

In general,

`position = len(string) / 2 (with the remainder discarded)`
`result = string[position]`

### Step 3 Give pseudocode for the work (if any) that needs to be done when the condition is *not* true.

Again, we need to find the position of the middle characters. If the length is 6, the starting position is 2, and the ending position is 3. That is, we would call

`result = string[2] + string[3]`

|c | r | a | t | e | s|
|---|---|---|---|---|---|
|0 | 1 | 2 | 3 | 4 | 5|
