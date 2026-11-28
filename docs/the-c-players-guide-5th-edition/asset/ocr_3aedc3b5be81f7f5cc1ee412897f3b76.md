# Sample Program:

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

# Objectives:

+   - Build a program that will allow a user, the pilot, to enter a number.
+   - If the number is above 100 or less than 0, keep asking.
+   - Clear the screen once the program has collected a good number.
+   - Ask a second user, the hunter, to guess numbers.
+   - Indicate whether the user guessed too high, too low, or guessed right.
+   - Loop until they get it right, then end the program.

# Challenge The Magic Cannon 100 XP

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

# Objectives:

+   - Write a program that will loop through the values between 1 and 100 and display what kind of blast the crew should expect. (The % operator may be of use.)
+   - Change the color of the output based on the type of blast. (For example, red for Fire, yellow for Electric, and blue for Electric and Fire).