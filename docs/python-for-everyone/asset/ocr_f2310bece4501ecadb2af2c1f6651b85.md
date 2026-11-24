```
```python
# def rollAgain() :
    userInput = input("Press the Enter key to roll again or enter Q to quit: ")
    if userInput.upper() == "Q" :
        return False
    else : return True
```
```

# Step 4 Roll and draw the dice.

How do we roll five dice? In Section 4.9.2, you learned how to simulate that using the random number generator. To roll five dice, call randint(1, 6) five times. Drawing the result of the simulated roll requires a bit more thought. We need to determine how to position each die on the canvas. A quick way to do this is to lay out each die based on the size of the dice, similar to laying tiles on a floor.

![](bbox=[0.52, 0.3, 0.68, 0.38])

The rollDice function is shown below. We need to clear the canvas before each roll to remove the five dice from the previous roll, so the function calls the clear canvas method. The drawing of a single die is handled by the drawDie function, which we design in the next step.

```
```python
# Simulates the rolling of 5 dice and draws the face of each die on a graphical
# canvas in two rows with 3 dice in the first row and 2 in the second row.
# @param canvas the graphical canvas on which to draw the dice
# @param size an integer indicating the dimensions of a single die
def rollDice(canvas, size) :
    # Clear the canvas of all objects.
    # Clear.clear()
    # Set the initial die offset from the upper-left corner of the canvas.
    xOffset = size
    yOffset = size
    # Roll and draw each of five dice.
    for die in range(5) :
        dieValue = randint(1, 6)
        drawDie(canvas, xOffset, yOffset, size, dieValue)
        if die == 2 :
            xOffset = size * 2
            yOffset = size * 3
        else :
            xOffset = xOffset + size * 2
```
```

# Step 5 Draw a single die.

How do we layout the dots on the face of a die? Think of the die face as a grid consisting of five rows of five columns, and locate the seven possible dot positions on the grid as shown here:

![](bbox=[0.52, 0.83, 0.68, 0.92])