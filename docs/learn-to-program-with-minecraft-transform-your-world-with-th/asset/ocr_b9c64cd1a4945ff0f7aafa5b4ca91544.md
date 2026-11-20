around a bit—have some fun! When you’re done, leave the dance floor and make sure it stops flashing. It won’t switch on again unless you run the program again to create a new dance floor.

**BONUS OBJECTIVE: PARTY'S OVER**

When the player is finished dancing on the dance floor, make the floor disappear. To do this, change the dance floor to air when the loop finishes.

# NESTED IF STATEMENTS AND WHILE LOOPS

You can write more powerful programs by using if statements and nested if statements inside while loops. You may have noticed a nested if statement in the code in Mission #37 (page 135).

In the following example, the nested if statement checks the last word that was printed and decides whether to print the words “mine” and “craft”. The loop repeats 50 times.

```
word = "mine"
count = 0
while count < 50:
    print(word)
    if word == "mine":
        word = "craft"
    else:
        word = "mine"
```

The word variable stores the first word that will be printed. The if statement in the loop checks whether the current word is “mine” and, if it is, changes the word to “craft” and prints it on the next iteration of the loop. If the word isn’t “mine”, it will be changed to “mine”. This is an infinite loop, so be sure to use CTRL+C to escape!

You can also nest elif statements and other while loops inside while loops.

The following program asks the user if they want to print all the numbers between one and a million:

```
userAnswer = input("Print the numbers between 1 and 1000000? (yes/no): ")
① if userAnswer == "yes":
    count = 1
②     while count < 1000000:
        print(count)
        count + 1
```

The if statement checks whether the user’s input is yes ①. If it is, the program runs the loop that is nested in the if statement ②. If the input is anything else, the program won’t run the loop and will finish.