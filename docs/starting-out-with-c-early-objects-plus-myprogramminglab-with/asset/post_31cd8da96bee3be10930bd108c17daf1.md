
## 16. The Speed of Sound

The speed of sound varies depending on the medium through which it travels. In general, sound travels fastest in rigid media, such as steel, slower in liquid media, such as water, and slowest of all in gases, such as air. The following table shows the approximate speed of sound, measured in feet per second, in air, water, and steel.

| Medium | Speed (feet per sec.) |
|---|---|
| Air | 1,100 |
| Water | 4,900 |
| Steel | 16,400 |

Write a program that displays a menu allowing the user to select air, water, or steel. After the user has made a selection, the number of feet a sound wave will travel in the selected medium should be entered. The program will then display the amount of time it will take. (Round the answer to four decimal places.)

Input Validation: Decide how the program should handle an illegal input for the menu choice or a negative value for the distance.

## 17. The Speed of Sound in Gases

When traveling through a gas, the speed of sound depends primarily on the density of the medium. The less dense the medium, the faster the speed will be. The following table shows the approximate speed of sound at 0 degrees Celsius, measured in meters per second, when traveling through carbon dioxide, air, helium, and hydrogen.

| Medium | Speed (meters per sec.) |
|---|---|
| Carbon dioxide | 258.0 |
| Air | 331.5 |
| Helium | 972.0 |
| Hydrogen | 1270.0 |

Write a program that displays a menu allowing the user to select one of these 4 gases. After a valid selection has been made, the program should ask the user to enter the number of seconds (0 to 30) it took for the sound to travel in this medium from its source to the location at which it was detected. The program should then report how far away (in meters) the source of the sound was from the detection location.

Input Validation: The program should ensure that the user has selected one of the available menu choices and should only prompt for the number of seconds if the menu choice is legal.

## 18. Spectral Analysis

If a scientist knows the wavelength of an electromagnetic wave she can determine what type of radiation it is. Write a program that asks for the wavelength in meters of an electromagnetic wave and then displays what that wave is according to the following chart. (For example, a wave with a wavelength of 1E-10 meters would be an X-ray.)

![](img/9245f44394d422ccff065269d9e9978e_266_0.png)

## 19. Long-Distance Calls

A long-distance carrier charges the following rates for telephone calls between the United States and Mexico:

| Starting Time of Call | Rate per Minute |
| :--- | :--- |
| 00:00–06:59 | $0.12 |
| 07:00–19:00 | 0.55 |
| 19:01–23:59 | 0.35 |

Write a program that asks for the starting time and the number of minutes of the call, and displays the charges. The program should ask for the time to be entered as a floating-point number in the form HH.MM. For example, 07:00 hours should be entered as 07.00, and 16:28 hours should be entered as 16.28.

Hint: To find the fractional part of the entered number you can use the following expression:

```
startTime - static_cast<int>(startTime)
```

Input Validation: Figure out what inputs are valid for startTime, and how the program will handle invalid inputs.

## 20. Freezing and Boiling Points

The following table lists the freezing and boiling points of several substances. Write a program that asks the user to enter a temperature, and then shows all the substances that will freeze at that temperature and all that will boil at that temperature. For example, if the user enters –20 the program should report that water will freeze and oxygen will boil at that temperature.

| Substance | Freezing Point (°F) | Boiling Point (°F) |
| :--- | :--- | :--- |
| Ethyl alcohol | –173 | 172 |
| Mercury | –38 | 676 |
| Oxygen | –362 | –306 |
| Water | 32 | 212 |

## 21. Internet Service Provider Part 1

An International Internet phone company has three different subscription packages for its customers:

- Package A: For $9.95 per month 5 hours of call time are provided. Additional usage costs $0.08 per minute.
- Package B: For $14.95 per month 10 hours of call time are provided. Additional usage costs $0.06 per minute.
- Package C: For $19.95 per month unlimited call time is provided.

Write a program that calculates a customer's monthly bill. It should input customer name, which package the customer has purchased, and how many hours were used. It should then create a bill that includes the input information and the total amount due. Wherever possible use named constants instead of numbers.

*Input Validation: Be sure the user only selects package A, B, or C.*

## 22. Internet Service Provider Part 2

Modify the program in problem 21 so it also displays how much money Package A customers would save if they purchased packages B or C, and how much money package B customers would save if they purchased package C. If there would be no savings, no message should be printed.

This page intentionally left blank

## CHAPTER 5 Looping

### TOPICS

- 5.1 Introduction to Loops: The while Loop
- 5.2 Using the while Loop for Input Validation
- 5.3 The Increment and Decrement Operators
- 5.4 Counters
- 5.5 The do-while Loop
- 5.6 The for Loop
- 5.7 Keeping a Running Total
- 5.8 Sentinels
- 5.9 Focus on Software Engineering: Deciding Which Loop to Use
- 5.10 Nested Loops
- 5.11 Breaking Out of a Loop
- 5.12 Using Files for Data Storage
- 5.13 Focus on Testing and Debugging: Creating Good Test Data
- 5.14 Central Mountain Credit Union Case Study
- 5.15 Tying It All Together: What a Colorful World

### 5.1 Introduction to Loops: The while Loop

**CONCEPT:** A loop is part of a program that repeats.

Chapter 4 included several programs that report a student's letter grade based on his or her numeric test score. But what if we want to find out the letter grade for every student in a class of twenty students? We would have to run the program twenty times. Wouldn't it be easier if we could simply indicate that the code should be repeated twenty times in a single run? Fortunately there is a mechanism to do this. It is called a loop.

A loop is a control structure that causes a statement or group of statements to repeat. C++ has three looping control structures: the while loop, the do-while loop, and the for loop. The difference between each of these is how they control the repetition.

### The while Loop

The while loop has two important parts: (1) an expression that is tested for a true or false value, and (2) a statement or block that is repeated as long as the expression is true. Figure 5-1 shows the general format of the while loop and a flowchart visually depicting how it works.

![](img/9245f44394d422ccff065269d9e9978e_270_0.png)

### Figure 5-1

```
while (condition)
{
   statement;
   statement;
   // Place as many statements
   // here as necessary
}
```

![](img/9245f44394d422ccff065269d9e9978e_270_1.png)

Let's look at each part of the while loop. The first line, sometimes called the loop header, consists of the key word while followed by a condition to be tested enclosed in parentheses. The condition is expressed by any expression that can be evaluated as true or false. Next comes the body of the loop. This contains one or more C++ statements.

Here's how the loop works. The condition expression is tested, and if it is true, each statement in the body of the loop is executed. Then, the condition is tested again. If it is still true, each statement is executed again. This cycle repeats until the condition is false.

Notice that, as with an if statement, each statement in the body to be conditionally executed ends with a semicolon, but there is no semicolon after the condition expression in parentheses. This is because while loop is not complete without the statements that follow it. Also, as with an if statement, when the body of the loop contains two or more statements, these statements must be surrounded by braces. When the body of the loop contains only one statement, the braces may be omitted. Essentially, the while loop works like an if statement that can execute over and over. As long as the expression in the parentheses is true, the conditionally executed statements will repeat.

Program 5-1 uses a while loop to print “Hello” five times.

```
1 // This program demonstrates a simple while loop.
2 #include <iostream>
3 using namespace std;
4 
5 int main()
6 {
```
