```
for item in iterable:
    # code to be executed
```

The for loop will iterate over the items in the iterable, and for each item, it will assign the value to the item variable and execute the code inside the loop. Here is an example of a for loop in Python that iterates over a list of numbers.

# Code 4.12 A Program to demonstrate for loop in Python that iterates over a list of numbers.

```
for i in [1, 2, 3, 4, 5]:
    print(i)
```

This for loop will print the numbers 1 through 5. It is also possible to use a break statement inside of a for loop to exit the loop early, or a continue statement to skip the remainder of the current iteration and move on to the next one.

```
for i in [1, 2, 3, 4, 5]:
    if i == 3:
        break
    print(i)
```

This for loop will print the numbers 1 and 2, and then exit when it encounters the number 3.

```
for i in [1, 2, 3, 4, 5]:
    if i % 2 == 0:
        continue
    print(i)
```

This for loop will print the odd numbers 1, 3, and 5, because the continue statement causes the loop to skip the remainder of the current iteration when i is even.

# Code 4.13 A Program to print sum of all the numbers given in a list.

```
numbers = [1, 2, 3, 4, 5]
sum = 0
for num in numbers:
    sum += num
print("Sum of all numbers:", sum)
```