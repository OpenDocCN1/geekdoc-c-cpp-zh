# # ELSE STATEMENTS

Now we'll look at a more advanced statement to use if we want to run a different piece of code when the if condition is False. That's where the else statement comes in.

An else statement works together with an if statement. First you write an if statement to run some code if the condition is True. After the if, you write an else statement to run other code when the condition evaluates to False. It's like you're saying, "If the condition is true, do this. Otherwise, do something else."

The following program will print "Ahhh! Zombies!" if more than 20 zombies are in a room; otherwise, it will print "You know, you zombies aren't so bad."

```
zombies = int(input("Enter the number of zombies: "))
if zombies > 20:
    print("Ahhh! Zombies!")
else:
    print("You know, you zombies aren't so bad.")
```

Like the if statement, the else statement uses a colon and indentation to indicate which code belongs to the body of the else statement. But the else statement can't be used by itself; an if must come before it. The else statement does not have its own condition; the body of the else statement runs only if the if statement's condition (zombies > 20 in this example) is not True.

Going back to the earlier password example, we can add an else statement to print a message when the password is incorrect, like this:

```
password = "cats"
attempt = input("Please enter the password: ")
if attempt == password:
    print("Password is correct.")
else:
    print("Password is incorrect.")
```

When the value of attempt matches the value of password, the condition will be True. The program runs the code that prints "Password is correct." When attempt does not match password, the condition will be False. The program runs the code that prints "Password is incorrect."

What if an else statement is used without an if statement? For example, if a program had just these two lines:

```
else:
    print("Nothing happened.")
```

Python wouldn't understand what was going on, and you'd get an error.