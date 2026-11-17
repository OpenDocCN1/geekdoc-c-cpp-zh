
### Step 3

Give pseudocode for the work (if any) that needs to be done when the condition is not true.

What do you want to do in the case that the condition of Step 1 is not fulfilled? Sometimes, you want to do nothing at all. In that case, use an if statement without an else branch.

In our example, the condition tested whether the price was less than $128. If that condition is not true, the price is at least $128, so the higher discount of 16 percent applies to the sale:

```
discount price = 0.84 x original price
```

### Step 4

Double-check relational operators.

First, be sure that the test goes in the right direction. It is a common error to confuse > and <.

Next, consider whether you should use the < operator or its close cousin, the <= operator.

What should happen if the original price is exactly $128? Reading the problem carefully, we find that the lower discount applies if the original price is less than $128, and the higher discount applies when it is at least $128. A price of $128 should therefore not fulfill our condition, and we must use <, not <=.

### Step 5

Remove duplication.

Check which actions are common to both branches, and move them outside. (See Programming Tip 3.4 on page 82.)

In our example, we have two statements of the form

```
discount price = __ x original price
```

They only differ in the discount rate. It is best to just set the rate in the branches, and to do the computation afterwards:

```
If original price < 128
discount rate = 0.92
Else
discount rate = 0.84
discount price = discount rate x original price
```

### Step 6

Test both branches.

Formulate two test cases, one that fulfills the condition of the if statement, and one that does not. Ask yourself what should happen in each case. Then follow the pseudocode and act each of them out.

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

### Step 7

Assemble the if statement in C++.

Type the skeleton

```
if ( )
{
}
else
{
}
```

and fill it in, as shown in Syntax 3.1 on page 78. Omit the else branch if it is not needed.
In our example, the completed statement is

```
if (original_price < 128)
{
    discount_rate = 0.92;
}
else
{
    discount_rate = 0.84;
}
discounted_price = discount_rate * original_price;
```

## Extracting the Middle

This Worked Example shows how to extract the middle character from a string, or the two middle characters if the length of the string is even.

![](img/a735f9b626e35f219906b2e4385b73b7_116_0.png)

![](img/a735f9b626e35f219906b2e4385b73b7_116_1.png)

### Random Fact 3.1 The Denver Airport Luggage Handling System

![](img/a735f9b626e35f219906b2e4385b73b7_116_2.png)

Making decisions is an essential part of any computer program. Nowhere is this more obvious than in a computer system that helps sort luggage at an airport. After scanning the luggage identification codes, the system sorts the items and routes them to different conveyor belts. Human operators then place the items onto trucks. When the city of Denver built a huge airport to replace an outdated and congested facility, the system designers went a step further. The new system was designed to replace the human operators with robotic carts. Unfortunately, the system plainly did not work. It was plagued by mechanical problems, such as luggage falling onto the tracks and jamming carts. Equally frustrating were the software glitches. Cars would inexplicably accumulate at certain locations when they were needed elsewhere.

The airport had been scheduled to open in 1993, but without a functioning luggage system, the opening was delayed for over a year while the contractor tried to fix the problems. The contractor never succeeded, and ultimately a manual system was installed. The delay cost the city and airlines close to a billion dollars, and the contractor, once the leading luggage systems vendor in the United States, went bankrupt. Clearly, it is very risky to build a large system based on a technology that has never been tried on a smaller scale. As robots and the software that controls them get better over time, they will take on a larger share of luggage handling in the future. But it is likely that this will happen in an incremental fashion.

![](img/a735f9b626e35f219906b2e4385b73b7_116_3.png)

The Denver airport originally had a fully automatic system for moving luggage, replacing human operators with robotic carts. Unfortunately, the system never worked and was dismantled before the airport was opened.

## 3.3 Multiple Alternatives

Multiple alternatives are required for decisions that have more than two cases.

In Section 3.1, you saw how to program a two-way branch with an if statement. In many situations, there are more than two cases. In this section, you will see how to implement a decision with multiple alternatives. For example, consider a program that displays the effect of an earthquake, as measured by the Richter scale (see Table 3).

The 1989 Loma Prieta earthquake that damaged the Bay Bridge in San Francisco and destroyed many buildings measured 7.1 on the Richter scale.

![](img/a735f9b626e35f219906b2e4385b73b7_117_0.png)

| Value | Effect |
| :--- | :--- |
| 8 | Most structures fall |
| 7 | Many buildings destroyed |
| 6 | Many buildings considerably damaged, some collapse |
| 4.5 | Damage to poorly constructed buildings |

The Richter scale is a measurement of the strength of an earthquake. Every step in the scale, for example from 6.0 to 7.0, signifies a tenfold increase in the strength of the quake.

In this case, there are five branches: one each for the four descriptions of damage, and one for no destruction. Figure 3 shows the flowchart for this multiple-branch statement.

You use multiple if statements to implement multiple alternatives, like this:

```cpp
if (richter >= 8.0)
{
   cout << "Most structures fall";
}
else if (richter > 7.0)
{
   cout << "Many buildings destroyed";
}
else if (richter > 6.0)
{
   cout << "Many buildings considerably damaged, some collapse";
}
else if (richter > 4.5)
{
   cout << "Damage to poorly constructed buildings";
}
else
   cout << "No destruction of buildings";
```

As soon as one of the four tests succeeds, the effect is displayed, and no further tests are attempted. If none of the four cases applies, the final else clause applies, and a default message is printed. (See the ch03/richter.cpp file for the full program.)

### Figure 3 Multiple Alternatives

![](img/a735f9b626e35f219906b2e4385b73b7_118_0.png)

Here you must sort the conditions and test against the largest cutoff first. Suppose we reverse the order of tests:

```cpp
if (richter >= 4.5) // Tests in wrong order
{
    cout << "Damage to poorly constructed buildings";
}
else if (richter >= 6.0)
{
    cout << "Many buildings considerably damaged, some collapse";
}
else if (richter >= 7.0)
{
    cout << "Many buildings destroyed";
}
else if (richter >= 8.0)
{
    cout << "Most structures fall";
}
```

When using multiple if statements, pay attention to the order of the conditions.

This does not work. Suppose the value of richter is 7.1. That value is at least 4.5, matching the first case. The other tests will never be attempted.

In this example, it is also important that we use a sequence of else if clauses, not just multiple independent if statements. Consider this sequence of independent tests:

```cpp
if (richter >= 8.0) // Didn't use else
{
    cout << "Most structures fall";
}
if (richter >= 7.0)
{
    cout << "Many buildings destroyed";
}
if (richter >= 6.0)
{
    cout << "Many buildings considerably damaged, some collapse";
}
if (richter >= 4.5)
{
    cout << "Damage to poorly constructed buildings";
}
```

Now the alternatives are no longer exclusive. If richter is 7.1, then the last three tests all match, and three messages are printed.

![](img/a735f9b626e35f219906b2e4385b73b7_119_0.png)

- 11. In a game program, the scores of players A and B are stored in variables score_a and score_b. Assuming that the player with the larger score wins, write a sequence of conditional statements that prints out "A won", "B won", or "Game tied".

- 12. Write a conditional statement with three branches that sets s to 1 if x is positive, to -1 if x is negative, and to 0 if x is zero.

- 13. How could you achieve the task of Self Check 12 with only two branches?

- 14. Beginners sometimes write statements such as the following:

```cpp
if (price > 100)
{
    discounted_price = price - 20;
}
else if (price <= 100)
{
    discounted_price = price - 10;
}
```

Explain how this code can be improved.

- 15. Suppose the user enters -1 into the richter.cpp program. What is printed?

- 16. Suppose we want to have the richter.cpp program check whether the user entered a negative number. What branch would you add to the if statement, and where?

Practice It Now you can try these exercises at the end of the chapter: R3.20, P3.1, P3.9, P3.10.
