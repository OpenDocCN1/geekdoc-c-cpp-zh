
Original input:
18,12312,171,763,98423,1208,216,11,500,18,241,0,32,20620,27,10

| (a) | (b) | (c) | (d) | (e) |
|---|---|---|---|---|
| 18 | U | 27 | 18 | R |
| 12312 | U | 27 | 0 | → L |
| 171 | L | 27 | 6 | → i |
| 763 | L | 27 | 7 | → g |
| 98423 | L | 27 | 8 | → h |
| 1208 | L | 27 | 20 | → t |
| 216 | L | 27 | 0 | → P |
| 11 | P | 9 | 2 | → ? |
| 500 | P | 9 | 5 | → |
| 18 | P | 9 | 0 | → U |
| 241 | U | 27 | 25 | → Y |
| 0 | U | 27 | 0 | → L |
| 32 | L | 27 | 5 | → e |
| 20620 | L | 27 | 19 | → s |
| 27 | L | 27 | 0 | → P |
| 10 | P | 9 | 1 | → ! |

![](img/c6c9f30cfd237a8095f8d8c075510e72_62_0.png)

Decoded message:
Right? Yes!

### Figure 10.4: Sample processing for the “Decode a Message” problem

Let’s get down to business on the items that remain. You may have noticed that I’ve made each of the conversions a separate item. I suspect that converting a number into a lowercase letter is going to be very similar to converting a number into an uppercase letter, but perhaps converting to a punctuation symbol will require something different. In any case, there’s no real downside to chopping up the list too finely; it just means you’ll be able to cross things off the list more often.

Let’s start with those integer-to-character conversions. From the Luhn formula program, we know the code required to read a character digit 0–9 and convert it to an integer in the range 0–9. How can we extend this method to deal with multidigit numbers? Let’s consider the simplest possibility: two-digit numbers. This looks straightforward. In a two-digit number, the first

## STORING CODE FOR LATER REUSE

The similarities between elements of the current problem and the previous problem review the importance of elements of source code in a manner that facilitates later review. Software developers talk a lot about reuse, which occurs when you use pieces of old software to build new software. Often this involves using an encapsulation of code or a built-in code variant. It’s just as important, though, to have easy access to prior solutions that you have written. Even if you aren’t copying old code outright, it allows you to reuse previously learned skills and techniques without having to relearn them. To maximize this benefit, strive to keep all the source code you write (mindful of any intellectual property agreements you may have with clients or employers, of course).

Whether you receive full benefit from previously written programs, though, depends largely on the care you take to store them away: code you can’t find is worthless. A good solution takes a step-by-step approach and write individual programs to test ideas separately before integrating them into the whole, make sure you save those intermediate programs, too. You may find it very convenient to have them available later when the similarity between your current program and the old program lies in one of the areas for which you wrote a test program.

digit is the tens digit, so we should multiply this individual digit by 10, and then add the value of the second digit. For example, if the number were 35, after reading the individual digits as characters 3 and 5, and converting these to the integers 3 and 5, we would obtain the overall integer we need by the expression 3 * 10 + 5. Let’s confirm this with code:

```
cout << "Enter a two-digit number: ";
char digitChar1 = cin.get();
char digitChar2 = cin.get();
int digit1 = digitChar1 - '0';
int digit2 = digitChar2 - '0';
int overallNumber = digit1 * 10 + digit2;
cout << "That number as an integer: " << overallNumber << "\n";
```

That works—the program outputs same two-digit number that we put in. We encounter a problem, however, when we try to extend this method. This program uses two different variables to hold the two character inputs, and while that causes no problems here, we certainly don’t want to extend that as a general solution. If we did, we would need as many variables as we have digits. That would get messy, and it would be difficult to modify if the range of possible numbers in the input stream varied. We need a more general solution to this subproblem of converting characters to integers. The first step to finding that general solution is to reduce the previous code to just two variables—one char and one int:

- `cout << "Enter a two-digit number: ";`
- `char digitChar = cin.get();`
- `int overallNumber = (digitChar - '0') * 10;`

```
digitChar = cin.get();
overallNumber += (digitChar - '0');
cout << "That number as an integer: " << overallNumber << "\n";
```

We accomplish this by doing all the calculations on the first digit before reading the second digit. After reading the first character digit ① in one step, we convert to an integer, multiply by 10, and store the result ②. After reading the second digit ③, we add its integer value to the running total ③. This is equivalent to the previous code while using only two variables, one for the last character read and one for the overall value of the integer. The next step is to consider extending this method to three-digit numbers. Once we do that, we're likely to see a pattern that will allow us to create a general solution for any number of digits.

When we try this, though, we encounter a problem. With the two-digit number, we multiplied the left digit by 10 because the left digit was in the tens position. The leftmost digit in a three-digit number would be in the hundreds position, so we would need to multiply that digit by 100. Then we could read in the middle digit, multiply it by 10, add it to the running total, and then read in the last digit and add it, as well. That should work, but it's not heading us in the direction of a general solution. Do you see the problem? Consider the previous statement: The leftmost digit in a three-digit number would be in the hundreds position. For a general solution, we won't know how many digits are in each number until we reach the next comma. The leftmost digit in a number with an unknown quantity of digits can't be labeled in the hundreds position or any other position. So how do we know what multiplier to use for each digit before adding to the running total? Or do we need another approach entirely?

As always, when stuck, it's a good idea to create a simplified problem to work on. The issue here is not knowing how many digits the number is going to have. The simplest problem that deals with this issue would be one that has just two possible digit counts.

### PROBLEM: READING A NUMBER WITH THREE OR FOUR DIGITS

Write a program to read a number character by character and convert it to an integer, using just one char variable and one int variable. The number will have either three or four digits.

This issue of not knowing the count of characters until the end but needing the count right from the beginning is analogous to the issue in the Luhn formula. In the Luhn formula, we didn't know whether the identification number had an odd or even length. In that case, our solution was to calculate the results two different ways and choose the appropriate one at the end. Could we do something like that here? If the number is either three or four digits, there are only two possibilities. If the number has three digits, the leftmost digit is the hundreds digit. If the number has four digits, the leftmost digit is the thousands digit. We could compute as if we had a three-digit number and as if we had a four-digit number and then choose the right number at the end, but the problem description allows us to have only one numeric variable. Let's relax that restriction to make some progress.

### PROBLEM: READING A NUMBER WITH THREE OR FOUR DIGITS, FURTHER SIMPLIFIED

Write a program to read a number character by character and convert it to an integer, using just one char variable and two int variables. The number will have either three or four digits.

Now we can put the “compute it both ways” method to work. We’ll process the first three digits two different ways and then see whether there is a fourth digit:

```cpp
cout << "Enter a three-digit or four-digit number: ";
char digitChar = cin.get();
① int threeDigitNumber = (digitChar - '0') * 100;
② int fourDigitNumber = (digitChar - '0') * 1000;
digitChar = cin.get();
threeDigitNumber += (digitChar - '0') * 10;
fourDigitNumber += (digitChar - '0') * 100;
digitChar = cin.get();
threeDigitNumber += digitChar - '0';
fourDigitNumber += (digitChar - '0') * 10;
digitChar = cin.get();
if ④(digitChar == '0') {
    cout << "Number entered: " << threeDigitNumber << "\n";
} else {
    ③ fourDigitNumber += (digitChar - '0');
    cout << "Number entered: " << fourDigitNumber << "\n";
}
```

After reading the leftmost digit, we multiply its integer value by 100, and store it in our three-digit variable ①. We also multiply the integer value by 1,000, and store it in our four-digit variable ②. This pattern continues for the next two digits. The second digit is treated both as a tens digit in a three-digit number and as a hundreds digit in a four-digit number. The third digit is treated as both a ones and a tens digit. After reading the fourth digit, we check to see whether it’s an end-of-line by comparing it to the number 10 ③ (as in the previous problem, this value may vary per operating system). If it is an end-of-line, the input was a three-digit number. If not, we still need to add the ones digit to the total ④.

Now we need to figure out how to get rid of one of the integer values. Suppose we removed the variable fourDigitNumber entirely. The value of threeDigitNumber would still be correctly assigned, but when we reached a point where we needed fourDigitNumber, we wouldn’t have it. Using the value in threeDigitNumber, is there some way to determine the value that would have
