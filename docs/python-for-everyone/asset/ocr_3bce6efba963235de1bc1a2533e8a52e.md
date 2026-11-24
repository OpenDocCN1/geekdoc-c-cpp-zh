Here's the complete program:

# ch06/scores.py

```
##
# This program computes a final score for a series of quiz scores: the sum after dropping
# the lowest score. The program uses a list.
#
#
def main():
    scores = readFloats()
    if len(scores) > 1:
        removeMinimum(scores)
        removeMinimum(scores)
        total = sum(scores)
        print("Final score:", total)
    else:
        print("At least two scores are required.")
#
## Reads a sequence of floating-point numbers.
# @return a list containing the numbers
#
def readFloats():
    # Create an empty list.
    values = []
    #
    # Read the input values into a list.
    print("Please enter values, Q to quit:")
    userInput = input("")
    while userInput.upper() != "Q":
        values.append(float(userInput))
        userInput = input("")
    #
    return values
#
## Removes the minimum value from a list.
# @param values a list of size >= 1
#
def removeMinimum(values):
    smallestPosition = 0
    for i in range(1, len(values)):
        if values[i] < values[smallestPosition]:
            smallestPosition = i
    values.pop(smallestPosition)
#
# Start the program.
#
main()
```

# Rolling the Dice

**Problem Statement** Your task is to analyze whether a die is fair by counting how often the values 1, 2, ..., 6 appear. Your input is a sequence of die toss values. You should print a table with the frequencies of each die value.

![](bbox=[0.06, 0.83, 0.2, 0.91])

![](bbox=[0.73, 0.82, 0.89, 0.91])