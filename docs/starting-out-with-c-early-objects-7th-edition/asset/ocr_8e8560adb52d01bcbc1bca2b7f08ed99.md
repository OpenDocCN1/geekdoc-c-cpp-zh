```
cost = 100; num = 0; # declarations
while cost > 0:
    item = float(input("Enter cost: "))
    total += item
    num += 1
# Display the total charges
print(f"The total charges are ${format(total, '.2f')}")
print(f"The total is ${total}")
```

Program Output with Example Input Shown in Bold
How many items are being returned? [4]Enter
Enter the cost of item 1: 10.00 Enter
Enter the cost of item 2: 5.00 Enter
Enter the cost of item 3: 2.99 Enter
Enter the cost of item 4: 0.00 Enter
The total is $17.99

# Checkpoint

# 5.20 Which loop (while, do-while, or for) is best to use in the following situations?

+   A) The user must enter a set of exactly 14 numbers.

+   B) A menu must be displayed for the user to make a selection.

+   C) A calculation must be made an unknown number of times. (Maybe even no times.)

+   D) A series of numbers must be entered by the user, terminated by a sentinel value.

+   E) A series of values must be entered. The user specifies exactly how many.

# 5.21 How many stars can be displayed in each of the following program segments?

```
A)
for (x = 0; x < 10; x++)
    for (y = 0; y < 10; y++)
        print
```