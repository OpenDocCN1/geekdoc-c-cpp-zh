```
# Otherwise, print it and keep going for a while.
print(number)
# Increment the loop counter.
counter += 1
print('Loop is done')
```

The first time you run that app, your output may look something like Figure 2-14. The second time, you may get something like Figure 2-15. There's just no way to predict the result because the random number is indeed random and not predictable (which is an important concept in many games).

```
import random
print("Numbers that aren't evenly divisible by 5")
counter = 0
while counter < 10:
    # Get a random number.
    number = random.randint(1, 999)
    if number % 5 == 0:
        # If it's evenly divisible by 5, bail out.
        break
    # Otherwise, print it and keep going for a while.
    print(number)
    # Increment the loop counter.
    counter += 1
print('Loop is done')

Numbers that aren't evenly divisible by 5
729
317
753
337
366
981
543
207
Loop is done
```

FIGURE 2-14: A while loop with break.

```
import random
print("Numbers that aren't evenly divisible by 5")
counter = 0
while counter < 10:
    # Get a random number.
    number = random.randint(1, 999)
    if number % 5 == 0:
        # If it's evenly divisible by 5, bail out.
        break
    # Otherwise, print it and keep going for a while.
    print(number)
    # Increment the loop counter.
    counter += 1
print('Loop is done')

Numbers that aren't evenly divisible by 5
437
377
197
Loop is done
```

FIGURE 2-15: The same code as in Figure 2-14 on a second run.