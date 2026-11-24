![](bbox=[0.22, 0.06, 0.82, 0.4])

FIGURE 2-12: In an infinite loop.

# Starting while loops over with continue

You can use if and continue in a while loop to skip back to the top of the loop just as you can with for loops. Take a look at the code in Figure 2-13 for an example.

```
import random
print("Odd numbers")
counter = 0
while counter < 101:
    # get a random number:
    number = random.randint(100, 999)
    # if it's an even number, don't print it.
    if number % 2 == 0:
        continue
    # if it's an odd number, print it and increment the counter.
    print(number)
    # Increment the loop counter.
    counter += 1
print("Loop is done")
Odd numbers
409
449
91
253
949
333
699
895
827
Loop is done
```

FIGURE 2-13: A while loop with continue.