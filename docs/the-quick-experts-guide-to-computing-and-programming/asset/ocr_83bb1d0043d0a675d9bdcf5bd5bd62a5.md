This function is very simple. It contains no parameters and it simply displays the introductory text for the game. Not all functions have to carry out calculations. This one simply contains a lot of text. The final print command contains no text, and it is simply to provide a blank line in the code before the next prompt appears.

# Use a loop

```
#This function stores the user’s choice for the tower they wish to enter
def whichtower():
    tower = ''
    while tower!='1' and tower!='2':
        print('Which tower do you want to enter? (1 or 2)')
        tower = input()
    return tower
```

So, the next function simply deals with the user's choice of which tower they wish to enter. The value they enter is stored in a variable called tower. Can you work out why the code is being dealt with in this way? The while command initiates a loop (this type of loop is known as the While loop) which will continue to operate while the given criteria is true. What does this mean? Run your code and when prompted to choose a tower to enter, try entering a number that isn't 1 or 2. See what happens... The code becomes stuck in the loop until you enter the value 1 or 2. The moment you do, it continues with the game.

![](bbox=[0.09, 0.7, 0.59, 0.97])