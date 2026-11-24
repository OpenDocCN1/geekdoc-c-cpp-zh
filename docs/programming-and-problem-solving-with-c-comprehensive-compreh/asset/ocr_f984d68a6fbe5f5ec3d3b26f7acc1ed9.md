two steps:

```
**Get Data**

Prompt the user to enter a four-digit year
Read the year
```

Next, we check whether the year that was read can be a leap year (is divisible by 4), and then we test whether it is one of the exceptional cases. Our high-level algorithm is as follows:

```
**Is Leap Year**

IF the year is not divisible by 4
then the year is not a leap year
ELSE check for exceptions
```

Clearly, we need to expand these steps with more detailed instructions, because neither the fourth graders nor the computer knows what “divisible” means. We use means-ends analysis to solve the problem of how to determine when something is divisible by 4. Our fourth graders know how to do simple division that results in a quotient and a remainder. We can tell them to divide the year by 4, and if the remainder is zero, then it is divisible by 4. Thus the first line is expanded into the following:

```
**Is Leap Year revised**

Divide the year by 4
IF the remainder is not 0
then the year is not a leap year
ELSE check for exceptions
```

Checking for exceptions when the year is divisible by 4 can be further divided into two parts: checking whether the year is also divisible by 100 and whether it is further divisible by 400. Given how we did the first step, this is easy:

```
**Checking for exceptions**
```