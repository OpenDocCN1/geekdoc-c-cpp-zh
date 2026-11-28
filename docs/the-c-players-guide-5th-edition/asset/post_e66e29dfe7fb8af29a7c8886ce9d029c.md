
```
for (int x = 1; x <= 5; x++)
    Console.WriteLine(x);
```

The **for** loop's parentheses contain the loop management code as three statements, separated by semicolons.

The first part, `int x = 1`, does any one-time setup needed to get the loop started. This nearly always involves declaring a variable and initializing it to its starting value.

The second part is the condition to evaluate every time through the loop. A **for** loop is more like a **while** loop than a **do-while** loop—if its condition is **false** initially, the **for** loop's body will not run at all.

The final part defines how to change the variable used in the loop's condition.

This change simplified things so that a block statement was no longer needed; I ditched the curly braces to simplify the code. But a **for** loop, like **while** and **do-while** loops, can use both single statements or block statements.

For certain types of loops, a **for** loop lets the meat of the loop stand out better than a **while** or **do-while** loop allows, but all of them have their place.

While most **for** loops use all three statements, any of them can be left out if nothing needs to be done. You will even occasionally encounter a loop that looks like `for (; ) { . . . }` to indicate a **for** loop with no condition and will loop forever, though I prefer **while (true) { . . . }** myself.

## BREAK OUT OF LOOPS AND CONTINUE TO THE NEXT PASS

The **break** and **continue** statements give you more control over how looping is handled.

A **break** statement forces the loop to terminate immediately without reevaluating the loop's condition. This lets us escape a loop we no longer want to keep running. The loop's condition is not reevaluated, so it means we can leave the loop while its condition is still technically **true**.

A **continue** statement will cause the loop to stop running the current pass through the loop but will advance to the next pass, recheck the condition, and keep looping if the condition still holds. You can think of **continue** as "skip the rest of this pass through the loop and continue to the next pass."

The following code illustrates each of these mechanics in a simple program that asks the user for a number and then makes some commentary on the number before going back to the start and doing it over again:

```
while (true)
{
    Console.Write("Think of a number and type it here: ");
    string input = Console.ReadLine();
    if (input == "quit" || input == "exit")
        break;

    int number = Convert.ToInt32(input);

    if (number == 12)
{
    Console.WriteLine("I don't like that number. Pick another one.");
    continue;
}
Console.WriteLine($"I like {number}. It's the one before {number + 1};");
}
```

This loop's condition is **true** and would never finish without a **break**. But if the user types **"quit"** or **"exit"**, the **break;** statement is encountered. This causes the flow of execution to escape the loop and carry on to the rest of the program.

If the user enters a 12, then the **continue** statement is reached. Instead of displaying the text about the number being good, it tells the user to pick another one. The flow of execution jumps to the loop's beginning, the condition is rechecked, and the loop runs again.

Most loops don't need **breaks** and **continues**. But the nuanced control is sometimes helpful.

## NESTING LOOPS

We saw that we could nest **if** statements inside other **if** statements. We can also nest loops inside of other loops. You can also put **if** statements inside of loops and loops inside of **if** statements.

Nested loops are common when you need to do something with every combination of two sets of things. For example, the following displays a basic multiplication table, multiplying the numbers 1 through 10 against the same set of numbers:

```
for (int a = 1; a <= 10; a++)
    for (int b = 1; b <= 10; b++)
        Console.WriteLine($"{a} * {b} = {a * b}");
```

This code displays a grid of *s based on the number of rows and columns dictated by **totalRows** and **totalColumns**.

```
int totalRows = 5;
int totalColumns = 10;

for (int currentRow = 1; currentRow <= totalRows; currentRow++)
{
    for (int currentColumn = 1; currentColumn <= totalColumns; currentColumn++)
        Console.Write("*");
    Console.WriteLine();
}
```

![](img/9ce8c0e963fe8294e46e67b61b01d03b_107_0.png)

**Challenge**

## The Prototype

**100 XP**

Mylara, the captain of the Guard of Consola, has approached you with the beginnings of a plan to hunt down The Uncoded One's airship. "If we're going to be able to track this thing down," she says, "we need you to make us a program that can help us home in on a location." She lays out a plan for a program to help with the hunt. One user, representing the airship pilot, picks a number between 0 and 100. Another user, the hunter, will then attempt to guess the number. The program will tell the hunter that they guessed correctly or that the number was too high or low. The program repeats until the hunter guesses the number correctly. Mylara claims, "If we can build this program, we can use what we learn to build a better version to hunt down the Uncoded One's airship."

### Sample Program:

```
User 1, enter a number between 0 and 100: 27
```

After entering this number, the program should clear the screen and continue like this:

```
User 2, guess the number.
What is your next guess? 50
50 is too high.
What is your next guess? 25
25 is too low.
What is your next guess? 27
You guessed your next guess!
What is your next guess?
```

### Objectives:

- Build a program that will allow a user, the pilot, to enter a number.
- If the number is above 100 or less than 0, keep asking.
- Clear the screen once the program has collected a good number.
- Ask a second user, the hunter, to guess numbers.
- Indicate whether the user guessed too high, too low, or guessed right.
- Loop until they get it right, then end the program.

## Challenge The Magic Cannon 100 XP

Skorin, a member of Consola's wall guard, has constructed a magic cannon that draws power from two gems: a fire gem and an electric gem. Every third turn of a crank, the fire gem activates, and the cannon produces a fire blast. The electric gem activates every fifth turn of the crank, and the cannon makes an electric blast. When the two line up, it generates a potent combined blast. Skorin would like your help to produce a program that can warn the crew about which turns of the crank will produce the different blasts before they do it.

A partial output of the desired program looks like this:

```
1: Normal
2: Normal
3: Fire
4: Normal
5: Electric
6: Fire
7: Normal
8: ...
```

### Objectives:

- Write a program that will loop through the values between 1 and 100 and display what kind of blast the crew should expect. (The % operator may be of use.)
- Change the color of the output based on the type of blast. (For example, red for Fire, yellow for Electric, and blue for Electric and Fire).

## LEVEL 12 ARRAYS

### Speedrun

- Arrays contain multiple values of the same type: `int[] scores = new int[3];`
- Square brackets access elements in the array, starting with 0: `scores[2] = scores[0] + scores[1];`
- Indexing from end: `int last = scores[^1];`
- Getting a range: `int[] someScores = scores[1..3];`
- Length tells you how many elements an array can hold: `scores.Length`
- Lots of ways to create arrays: `new int[3], new int[] { 1, 2, 3 }, new [] { 1, 2, 3 }`
- Arrays can be of any type, including arrays of arrays (string[][], int[][][]).
- The foreach loop: `foreach (int score in scores) { ... }`
- Multi-dimensional arrays: `int[,] grid = new int[3, 3];`

Imagine you're making a high scores table for a game. It is easy to see how we could make a variable to represent a single score. Maybe we'd use `int` or `uint` for its type. But we need *many* scores, not just one. Using only what we already know, you could imagine making several variables for the different scores. If we want a Top 10, perhaps we'd do something like:

```
int score1 = 100;
int score2 = 95;
int score3 = 92;
// Keep going to 10.
```

It technically works. Writing out ten variables is not so bad to write out. But let's hope we don't change our minds and want 100 or 1000!

C# can create space for a whole collection of values all at once. This is called an *array*. A single variable can store an array of values, and each item within the array can be accessed by its index—its number in the array. Thus, instead of creating `score1`, `score2`, etc., we can create a single `scores` array for the job.
