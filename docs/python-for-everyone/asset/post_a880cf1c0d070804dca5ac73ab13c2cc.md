
- R1.8 What does this program print? Pay close attention to spaces.

  ```
  print("Hello", "World", "!")
  ```

- R1.9 What is the compile-time error in this program?

  ```
  print("Hello", "World!")
  ```

- R1.10 Write three versions of the hello.py program that have different compile-time errors. Write a version that has a run-time error.

- R1.11 How do you discover compile-time errors? How do you discover run-time errors?

- R1.12 Write an algorithm to settle the following question: A bank account starts out with $10,000. Interest is compounded monthly at 0.5 percent per month. Every month, $500 is withdrawn to meet college expenses. After how many years is the account depleted?

- R1.13 Consider the question in Exercise R1.12. Suppose the numbers ($10,000, 6 percent, $500) were user selectable. Are there values for which the algorithm you developed would not terminate? If so, change the algorithm to make sure it always terminates.

- R1.14 In order to estimate the cost of painting a house, a painter needs to know the surface area of the exterior. Develop an algorithm for computing that value. Your inputs are the width, length, and height of the house, the number of windows and doors, and their dimensions. (Assume windows and doors have a uniform size.)

- R1.15 You want to decide whether you should drive your car to work or take the train. You know the one-way distance from your home to your place of work, and the fuel efficiency of your car (in miles per gallon). You also know the one-way price of a train ticket. You assume the cost of gas at $4 per gallon, and car maintenance at 5 cents per mile. Write an algorithm to decide which commute is cheaper.

- R1.16 You want to find out which fraction of your car's use is for commuting to work, and which is for personal use. You know the one-way distance from your home to work. For a particular period, you recorded the beginning and ending mileage on the odometer and the number of work days. Write an algorithm to settle this question.

- R1.17 In How To 1.1, you made assumptions about the price of gas and annual usage to compare cars. Ideally, you would like to know which car is the better deal without making these assumptions. Why can't a computer program solve that problem?

- R1.18 The value of \(\pi\) can be computed according to the following formula:

  \[
  \frac{\pi}{4} = 1 - \frac{1}{3} + \frac{1}{5} - \frac{1}{7} + \frac{1}{9} - \dots
  \]

  Write an algorithm to compute \(\pi\). Because the formula is an infinite series and an algorithm must stop after a finite number of steps, you should stop when you have the result to six significant digits.

- R1.19 Suppose you put your younger brother in charge of backing up your work. Write a set of detailed instructions for carrying out his task. Explain how often he should do it, and which files he needs to copy from which folder to which location. Explain how he should verify that the backup was carried out correctly.

- **Business R1.20** Imagine that you and a number of friends go to a luxury restaurant, and when you ask for the bill you want to split the amount and the tip (15 percent) between all. Write pseudocode for calculating the amount of the money that everyone has to pay. Your program should print the amount of the bill, the tip, the total cost, and the amount each person has to pay. It should also print how much of what each person pays is for the bill and for the tip.

## PROGRAMMING EXERCISES

- **P1.1** Write a program that prints a greeting of your choice, perhaps in a language other than English.

- **P1.2** Write a program that prints the sum of the first ten positive integers, 1 + 2 + ... + 10.

- **P1.3** Write a program that prints the product of the first ten positive integers, 1 x 2 x ... x 10. (Use * to indicate multiplication in Python.)

- **P1.4** Write a program that prints the balance of an account after the first, second, and third year. The account has an initial balance of $1,000 and earns 5 percent interest per year.

- **P1.5** Write a program that displays your name inside a box on the screen, like this:

  +------+
  | Dave |
  +------+

- **P1.6** Write a program that prints your name in large letters, such as

  * * * * * * * * * * * * * * * *
  * * * * * * * * * * * * * * * *
  * * * * * * * * * * * * * * * *
  * * * * * * * * * * * * * * * *
  * * * * * * * * * * * * * * * *

- **P1.7** Write a program that prints a face similar to (but different from) the following:

  ///////////
  (+ o o +)
  | ^ |
  | '-' |
  +-----+

- **P1.8** Write a program that prints an imitation of a Piet Mondrian painting. (Search the Internet if you are not familiar with his paintings.) Use character sequences such as @@@@ or ::: to indicate different colors, and use - and | to form lines.

- **P1.9** Write a program that prints a house that looks exactly like the following:

  +
  ++
  + + +
  +---+
  | - |
  +-+-+-+

- P1.10 Write a program that prints an animal speaking a greeting, similar to (but different from) the following:

     ^   ^       -----
    ( \_/ )     / Hello \\
    ( = )    < Junior |
     ( )      / Coder! |
    (   )    -------

- P1.11 Write a program that prints three items, such as the names of your three best friends or favorite movies, on three separate lines.

- P1.12 Write a program that prints a poem of your choice. If you don't have a favorite poem, search the Internet for "Emily Dickinson" or "e e cummings".

- P1.13 Write a program that prints the United States flag, using * and = characters.

- **Business P1.14** Write a program that prints a two-column list of your friends' birthdays. In the first column, print the names of your best friends; in the second column, print their birthdays.

- **Business P1.15** In the United States there is no federal sales tax, so every state may impose its own sales taxes. Look on the Internet for the sales tax charged in five U.S. states, then write a program that prints the tax rate for five states of your choice.

  Sales Tax Rates

  Alaska: 0%
  Hawaii: 4%
  ...

- **Business P1.16** The ability to speak more than one language is a valuable skill in today's labor market. One of the basic skills is learning to greet people. Write a program that prints a two-column list with the greeting phrases shown in the following table; in the first column, print the phrase in English, in the second column, print the phrase in a language of your choice. If you don't speak any language other than English, use an online translator or ask a friend.

| List of Phrases to Translate |
| :--- |
| Good morning. |
| It is a pleasure to meet you. |
| Please call me tomorrow. |
| Have a nice day! |

## ANSWERS TO SELF-CHECK QUESTIONS

- 6. (1) It would be very tedious to do so.
(2) Programs that are written for one CPU are not portable to a different CPU type.

- 7. Ease of use and portability.

- 8. The answer varies among systems. A typical answer might be `/home/dave/cs1110/hello.py` or `c:\Users\Dave\workspace\hello\hello.py`

- 9. You back up your files and folders.

- 10. Change world to your name (here, Dave): print("Hello, Dave!")

  ```
  print("H")
  print("e")
  print("l")
  print("l")
  print("o")
  ```

- 12. No. The interpreter would look for an item whose name is hello. You need to enclose hello in quotation marks: print("Hello")

- 13. My Lucky numbers are 17 29

- 14. Hello a blank line World

- 15. This is a compile-time error at the point of the ! symbol.

- 16. This is a compile-time error at the point of the { symbol.

- 17. This is a compile-time error. The interpreter will either complain of an indentation error or a syntax error because plain sentences cannot be used as instructions.

- 18. It is a run-time error. After all, the program had been compiled in order for you to run it.

- 19. When a program has compile-time errors, the interpreter stops translating the instructions and does not execute the program.

- 20. 4 years:

  | Year | Amount |
  |------|--------|
  | 0 | 10,000 |
  | 1 | 12,000 |
  | 2 | 14,400 |
  | 3 | 17,280 |
  | 4 | 20,736 |

- 21. Is the number of minutes at most 300?
a. If so, the answer is $29.95 \times 1.125 = $33.70$.
b. If not,
1. Compute the difference: (number of minutes) - 300.
2. Multiply that difference by 0.45.
3. Add $29.95.
4. Multiply the total by 1.125. That is the answer.

- 22. No. The step If it is more attractive than the "best so far" is not executable because there is no objective way of deciding which of two photos is more attractive.

- 23. Pick the first photo and call it "the most expensive so far". For each photo in the sequence If it is more expensive than "the most expensive so far" Discard "the most expensive so far". Call this photo "the most expensive so far". The photo called "the most expensive so far" is the most expensive photo in the sequence.

- 24. The first black marble that is preceded by a white one is marked in blue:
○ ○ ● ● ● ●
Switching the two yields
○ ○ ○ ● ● ●
The next black marble to be switched is
○ ○ ○ ● ● ●
yielding
● ● ● ○ ○ ○
The next steps are
● ● ● ○ ○ ○
● ● ● ○ ○ ○
● ● ○ ● ○ ○
Now the sequence is sorted.

- 25. The sequence doesn't terminate. Consider the input ○ ○ ● ○ ● ●. The first two marbles keep getting switched.
