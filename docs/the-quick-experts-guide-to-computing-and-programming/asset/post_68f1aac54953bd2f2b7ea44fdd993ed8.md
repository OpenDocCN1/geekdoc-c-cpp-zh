
```
20. elif guess < No2Guess: # Otherwise, is the number too low?
21. print('Too low')
22. guess = int(input("Enter another guess"))
23. turn += 1 # Increment the number of attempts by 1
```

## THE BOFFIN BIT

![](img/fa837e6e349b0b7e10a4abac6b926c56_42_0.png)

### COMMENTS

Comments help you remember what you wrote and why, and they also help make your code more readable to others. In the source code, you'll see comments in bold for every new and main function to explain the purpose of what it does. Python recognises comments by the hashtag '#'. Everything that follows this symbol on a line is ignored. For example, take the first line of the source code: 'import random' is the actual code, everything after that is a comment explaining what it is.

The # symbol defines a single-line comment, but it is possible to write comments over multiple lines. You can begin your multi-line comment with three single apostrophes and finish it in the same way:

```python
'''this is a
multi-line
comment'''
```

## Using the Random module

Now it's time to get your programming goggles on and take a look at the first line of the source code:

```
import random # Imports a module that deals with random numbers
```

## THE BOFFIN BIT

![](img/fa837e6e349b0b7e10a4abac6b926c56_43_0.png)

### WHAT IS A MODULE?

Modules are Python files that store a function's definitions. This allows the function to be stored in one file but used several times in different files without you having to copy them out again. There are lots of existing modules for different purposes, and you may want to spend some time exploring these. For example, Random.py is a function that calculates random numbers of varying types; Time.py is a collection of time and date related functions, including a timer that works in real time.

It is possible for you to also create your own modules. Since Python is open source, many developers have continued to create their own modules and then made them freely available. A popular example of this is the module PyGame. Pygame allows you to add graphics to your games.

Hmmm, did somebody just say pie?

![](img/fa837e6e349b0b7e10a4abac6b926c56_43_1.png)

http://www.python.org

Random is a module in Python that deals with random numbers. By simply writing 'import random' we are importing the entire Random module and all the functions contained within it. When you wish to use a function from within a module, you will need to reference the name of the module before you write the name of the function: No2Guess = random.randint(1,20). A variable called No2Guess has been declared. We want this to store the computer's randomly generated number. So we assign to it a random number and use a function that we've imported from the random module: randint. Randint is a function from within the Random module that gives us a random number, anywhere from 1 to 20.

### Setting a variable

```
print('I have guessed a number between 1 and 20. Can you work out what it is?')
turn = 1
```

The third line prints out your introductory message. The fifth line declares a variable called turn (this will store the number of attempts made by the user) and sets the initial value at 1. Usually variables have an initial value of 0, especially if they are being used as counters. However, we know that each player will have at least one attempt, so we can set the variable to 1 here.

### Converting string to whole numbers

```
guess = int(input("enter your guess, you have 10 attempts"))
```

In the seventh line, 'guess' stores the user's suggested number. The next part of the code creates an input prompt i.e. this is where the computer asks the question and then waits for an answer from the user. The message displayed to the user is written in the quotation marks, and the computer waits until the user has provided an answer and hit enter, before it moves on to execute the next instruction in your program. So far, so good.

![](img/fa837e6e349b0b7e10a4abac6b926c56_45_0.png)

### SAY WHAT?

> “Great coders are today’s rock stars.”
> will.i.am

However, because by default this form of input recognises data as 'string' (i.e. text) the computer will not be able to do numerical comparisons with it. Therefore, the text needs to be recognised as a number, and that is what the function int() does. int() is a built-in instruction that deals with whole numbers (integers). We can use it to convert the text into a numerical value. In this case, the numerical value is the user's guess. It is possible to separate this code out onto separate lines, but, for efficiency, we can simply incorporate it into one line.

### Loop and IF statement

The ninth line of your source code (page 40) reads:

```
for loopCounter in range(10):
```

This creates a loop, which runs for a limited number of attempts. (Have you gone loopy yet?) In this case, the user has a maximum of 10 attempts. Try varying the number in the brackets. You can make the game more difficult, by limiting the number of guesses to 5, or make it easier by increasing it to 15 or 20.

```
if guess == No2Guess:
    print('Congratulations, you won!')
    print('You won in', turn, 'tries')
```

Now we begin the section of code that allows the computer to work out whether the user's guess was correct, too high or too low. The first part of this code sets the criteria for the IF statement (see page 34). Here, we are simply asking if the guess entered by the user is the same as the number generated by the computer.

The indented code below will be triggered if the answer is yes. So, when the number guessed by the user matches the number generated by the computer, the user has won the game. A congratulations message will be printed, along with a record of the number of attempts they made. The 'break' command at the end closes and exits the user from the loop.

```python
elif guess > No2Guess:
    print('Too high')
    guess = int(input("Enter another guess"))
    turn += 1
```

The elif command means 'else if...'. So, if the criteria is false, then the number will be checked to see if it's too high or too low. In this instance, we can check to see if the guess made by the user is higher than the computer's number. If this is the case, then an appropriate message will be given to the user, telling them that it's too high. They will then be prompted to enter another guess. The turn += 1 line simply adds the value '1' to the number already in the variable called 'turns'. Therefore, recording the number of attempts made to guess the number.

```python
elif guess < No2Guess:
    print('Too low')
    guess = int(input("Enter another guess"))
    turn += 1
```

This is the final criteria of the IF statement: if the number guessed is neither correct or too high, a comparison is made to check if the number of guesses is too low. Users are given another attempt and the number of attempts made is recorded.

![](img/fa837e6e349b0b7e10a4abac6b926c56_46_0.png)

![](img/fa837e6e349b0b7e10a4abac6b926c56_46_1.png)

![](img/fa837e6e349b0b7e10a4abac6b926c56_46_2.png)

## *DIY DUDE*

Below are possible modifications that you can make to your game:

- 1. Welcome each player individually
- 2. The user plays against another player
- 3. The game doesn't end automatically when the answer is guessed correctly; instead it repeats, allowing multiple 'plays' until the user doesn't want to play any more.

Try to make the suggested modifications yourself. Remember, write out your pseudo code before you start creating your solution. This will make the process much easier.

### Modification 1:

For this you are likely to need an additional variable to store the username. This username is then used as part of the welcome string to welcome the user. Since the username is stored as a variable, it can also be called back again at the end for a personalised goodbye message.

### Modification 2:

Decide how you want a second player to interact. If the first player suggests a number for the second to guess, you may need to rethink quite a lot of the structure of your game. For example, by default, whatever number the first user enters will appear on screen. The game is no fun if the second user can see the answer before they begin!

Perhaps both players could take turns guessing? Again, you will still need to continue to use a selection of variables, loops and IF statements.

![](img/fa837e6e349b0b7e10a4abac6b926c56_47_0.png)
