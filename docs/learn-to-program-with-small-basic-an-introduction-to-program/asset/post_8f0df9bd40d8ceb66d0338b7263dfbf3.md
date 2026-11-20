
These two ways of updating the score variable are basically the same, but the second method’s more common, and you’ll see it all the time in other people’s programs.

## Using Spaces for Readability

Add tabs and spaces to make your expressions more readable. For example, look at these two expressions:

```
x=y*10^(x-3)-z
x = y + 10 * (x - 3) - z
```

They’re the same to Small Basic, but the spaces in the second line make it easier for humans (and other nonrobots) to read.

## TRY IT OUT 4-1

The following program finds the average of the weekly hours you spend on homework for two classes. First, identify all the variables in this program. What does this program display when you run it? Try it out!

```
mathHours = 8
scienceHours = 6
avgHours = (mathHours + scienceHours) / 2
TextWindow.Write("I spend " + mathHours)
TextWindow.WriteLine(" hours a week on math homework and " + scienceHours)
TextWindow.WriteLine(" hours a week on science homework. ")
TextWindow.WriteLine("The average of " + mathHours + " and ")
TextWindow.WriteLine(scienceHours + " is " + avgHours + ".")
```

Now swap in the actual weekly hours you spend on two classes. How long do you spend on homework? Show the results to your parents—it might be a good primer before you discuss your report card!

## Rules for Naming Variables

The names you give to variables are called identifiers. Variable names can include letters (lowercase and uppercase), digits (0 to 9), and underscore characters (_). You can name variables anything, as long as you follow a few rules:

- 1. The name must start with a letter or underscore. It can’t start with a number.
- 2. Don’t use any of Small Basic’s keywords, like If, Else, Then, And, or While. These keywords have special meanings, and they can’t be used for anything else. You’ll learn more about them later in this book.
- 3. Variable names in Small Basic are case insensitive; side, SIDE, and siDE are the same variable.

Based on these rules, MyAddress, totalScore, player1, sum, room_temperature, and x123 are all valid variable names.

In addition to the rules we mentioned, programmers also use other guidelines when naming variables. These conventions are good programming practices, and you should follow them, too. Let’s look at these additional conventions.

## Say What You Mean

Although you can name a variable anything, we recommend you choose a name that explains what the variable is for. For example, using a variable named address to store a person’s address makes more sense than using a variable named xy123 or tacoTruck.

## Find the Right Length

Avoid single-letter names like n, j, x, and w, unless their meanings are very clear, or you’ll just make your program harder to read and understand. But don’t use names that are so long that they put your friends to sleep, either! Choose short, meaningful names instead. For example, use name or presidentName instead of the_name_of_the_president.

## Stick with Your Style

It’s currently popular to name variables by starting with a lowercase letter and then capitalizing the first letter of each additional word, like sideLength, firstName, roomTemp, variablesAteMyHomework, and scoobyDoo. This naming style is called camel case because it has a hump in the middle. But don’t worry—camel-cased variables won’t spit!

This book uses camel case, but if you prefer a different style, that’s okay. Just use one naming convention and stick to it. Although Small Basic is case insensitive when it comes to variable names, you should be consistent about casing when you name your variables. If you name a variable firstName, use the same capitalization throughout your program. The IntelliSense auto-complete feature can help you. Let’s see how.

## Let IntelliSense Work for You

When you create a variable in your program, the name of that variable is added to the IntelliSense drop-down menu. When you want to reuse a variable (or check its case), just type the first few letters and look for it in IntelliSense, shown in Figure 4-2. Small Basic finishes your variable names, just like a best friend who finishes your . . . sandwiches!

![](img/4f18c322037ed1f8f46837dd6e5e99d0_62_0.png)

Figure 4-2: How a variable is added to the IntelliSense menu

Note how the name of the variable created in the first statement (InterestRate) appears in the menu. When I started to type in on the second line, the IDE highlighted the name of the variable. Pressing the ENTER key auto-completes what I started to type. Thanks, IntelliSense!

## Avoid Naming Variables After Methods

Method names aren't reserved keywords, so you could use them as variable names. For example, Small Basic won't complain if you write this:

```
writeline = 5
TextWindow.writeline(writeline)
```

Although this is valid, we strongly recommend you don't name your variables after existing methods. The world is confusing enough already.

## TRY IT OUT 4-2

Which of these variable names are invalid? If the name's invalid, explain why.

- myBook
- 1MoreRound
- $FinalScore
- Level2

For each of the following values, what would you name a variable that represents it, and why?

- The score of a player in a game
- The hypotenuse of a right triangle
- The number of floors in a building
- The number of miles a car can drive per gallon of fuel
- The number of licks it takes to get to the center of a Tootsie Pop

## Simplifying Expressions

Variables can make calculating arithmetic expressions easier. Let’s say you want to write a program that evaluates this expression:

1 / 5 + 5 / 7
7 / 8 - 2 / 3

You can write a bunch of different programs that would all give you the right answer. For example, you could write a statement that evaluates the whole expression at once:

```
TextWindow.WriteLine((1 / 5 + 5 / 7) / (7 / 8 - 2 / 3))
```

Or you might evaluate the numerator and the denominator separately, and then display the result of their division:

```
num = (1 / 5) + (5 / 7)   ' Finds the numerator
den = (7 / 8) - (2 / 3)   ' Finds the denominator
TextWindow.WriteLine(num / den)   ' Does the division
```

You could also evaluate each fraction separately and then display the result of the combined expression:

```
a = 1 / 5
b = 5 / 7
c = 7 / 8
d = 2 / 3
answer = (a + b) / (c - d)
TextWindow.WriteLine(answer)
```

Although these three programs give you the same answer, each program uses a different style. The first program is the “chubby bunny” of programming: it crams everything into one statement. If the original expression was more complex, the statements would be really hard to follow. The third program does the opposite: it represents every fraction in the expression with a variable, and that can also be hard to read.

If you’re Goldilocks, the second solution is your “just right.” It breaks down the expression into just enough parts to make the program easier to understand. The variables num and den clearly represent the numerator and the denominator.

As these examples show, there’s often more than one way to solve a problem. If you ever get stuck on a problem, try breaking it into more manageable pieces!

## TRY IT OUT 4-3

Write a program that evaluates the following expression. Try taking a couple different approaches. Try doing it while dancing! Don't be shy!

1 / 9 + 9 / 7 / 8
1 / 5 + 6 / 7 / 7

## Using Variables to Solve Problems

People often solve problems without really thinking through every step of the process. But computers can't do this: they need you to think through each step for them (at least until *The Terminator* or *The Matrix* come true). That's why it takes some planning to use a computer to solve a problem. When developing a solution to a programming problem, you should do this:

- 1. Understand what the problem is.
- 2. Design a solution.
- 3. Write the program.
- 4. Test the program to make sure it works as you expect it to.

Let's say you want to create a program that computes the area of a circle with a given radius. To solve the problem, you need to answer these basic questions:

- 1. What do you need the program to output?
- 2. What input do you need, and where will the program get this input from?
- 3. What processing will the program have to do to turn the input into the output?

For this problem, here's how you'd answer those questions:

- 1. Your program needs to output the area of a circle. It'll show this output to the user in the text window.
- 2. This program needs a single input from your user: the radius of the circle.
- 3. Your program will need to compute the area using this formula, which might be familiar from math class:
      area = π x (radius)²

> **NOTE** The Greek letter π, pronounced pi, is a special number that can be rounded to 3.1416. We gave you free pi!
