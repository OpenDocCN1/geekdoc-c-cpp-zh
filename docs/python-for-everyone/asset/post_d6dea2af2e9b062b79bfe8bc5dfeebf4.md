
### Business P6.33

Improve the program of Exercise P6.32 so that it displays the top customers, that is, the topn customers with the largest sales, where topn is a value that the user of the program supplies. Implement a function def nameOfBestCustomers(sales, customers, topn) If there were fewer than topn customers, include all of them.

### Science P6.34

Sounds can be represented by a list of “sample values” that describe the intensity of the sound at a point in time. The program ch06/soundeffect.py reads a sound file (in WAV format), calls a function process for processing the sample values, and saves the sound file. Your task is to implement the process function by introducing an echo. For each sound value, add the value from 0.2 seconds ago. Scale the result so that no value is larger than 32767.

![](img/750b92790cdabe8df976962ba8bc905d_360_0.png)

### Science P6.35

You are given a table of values that give the height of terrain at different points in a square. Write a function def floodMap(heights, waterLevel) that prints out a flood map, showing which of the points in the terrain would be flooded if the water level was the given value. In the flood map, print a * for each flooded point and a space for each point that is not flooded. Here is a sample map:

```
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
* * * * * * * * * *
```

Then write a program that reads one hundred terrain height values and shows how the terrain gets flooded when the water level increases in ten steps from the lowest point in the terrain to the highest.

![](img/750b92790cdabe8df976962ba8bc905d_360_1.png)

### Science P6.36

Sample values from an experiment often need to be smoothed out. One simple approach is to replace each value in a list with the average of the value and its two neighboring values (or one neighboring value if it is at either end of the list). Implement a function def smooth(values, size) that carries out this operation. You should not create another list in your solution.

### Science P6.37

Modify the ch06/animation.py program to show an animated sine wave. In the ith frame, shift the sine wave by 5 x i degrees.

## Science P6.38

Write a program that models the movement of an object with mass m that is attached to an oscillating spring. When a spring is displaced from its equilibrium position by an amount x, Hooke's law states that the restoring force is F = -kx where k is a constant that depends on the spring. (Use 10 N/m for this simulation.) Start with a given displacement x (say, 0.5 meter). Set the initial velocity v to 0. Compute the acceleration a from Newton's law (F = ma) and Hooke's law, using a mass of 1 kg. Use a small time interval Δt = 0.01 second. Update the velocity—it changes by a * Δt. Update the displacement—it changes by v * Δt. Every ten iterations, plot the spring displacement as a bar, where 1 pixel represents 1 cm. Use the technique in Section 2.6 for creating an image.

![](img/750b92790cdabe8df976962ba8bc905d_361_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_361_1.png)

## ANSWERS TO SELF-CHECK QUESTIONS

- 1. primes = [2, 3, 5, 7, 11]
- 2. 2, 3, 5, 3, 2
- 3. 3, 4, 6, 8, 12
- 4. values[0] = 10 values[9] = 10 or better: values[len(values) - 1] = 10
- 5. words = ["Yes", "No"]
- 6. No. Because you don't store the values, you need to print them when you read them. But you don't know where to add the <= until you have seen all values.
- 7. ["Sue", "Fritz", "Lee"]
- 8. while element in values : values.remove(element)
- 9. No. For example, if a = [1, 1] and b = [1, 1, 1], they are not equal. If a and b both have the same length, however, then they must be equal.
- 10. The first is the list [2, 2, 2], and the second is the list [3, 3].
- 11. Concatenate with an empty list: copy = [] + original
- 12. sum(values)/len(values)
- 13. 20 <= largest value 10 20 <= largest value
- 14. count = 0 for x in values : if x == 0 : count = count + 1
- 15. If all elements of values are negative, then the result is incorrectly computed as 0.
- 16. for i in range(len(values)) : print(values[i], end="") if i < len(values) - 1 : print(" ")

Now you know why we set up the loop the other way:

- 17. If the list has no elements, then the program terminates with an exception.
- 18. When you visit the elements in reverse order, there is no special case when removing the match. For example i = len(words) - 1 while i > 0 : if len(words[i]) < 4 : words.pop(i) i = i - 1

```
numbers = squares(5)
```

```
def fill(values, value) :
    for i in range(len(values)) :
        values[i] = value
```

The function returns a list whose length is given in the first argument. The list is filled with random integers between 0 and n.

The contents of scores are unchanged. The reverse function returns a new list with the reversed numbers.

| values | result | i |
|---|---|---|
| [1, 4, 9] | [] | 0 |
| [0] | | Y |
| [9, 4] | 2 | |

Use min and index:

```
smallest = min(values)
pos = values.index(min(values))
values[pos] = 0
```

As in the example of the preceding section, the algorithm for finding the minimum can be modified to yield the position instead.

Find the minimum value.
Calculate the sum.
Subtract the minimum value.

Use the algorithm for counting matches (Section 6.3.6) twice, once for counting the positive values and once for counting the negative values.

```
flag = True
for i in range(len(values)) :
    if values[i] > 0 :
        if flag :
            flag = False
        else :
            print(", ", end="")
    print(values[i], end="")
```

Note that you can no longer use i > 0 as the criterion for printing a separator.

Use the algorithm to collect all positive elements in a list, then use the algorithm in Section 6.3.3 to print the list of matches.

The paperclip for i assumes positions 0, 1, 2, 3. When i is incremented to 4, the condition i < length / 2 becomes false, and the loop ends.

Similarly, the paperclip for j assumes positions 4, 5, 6, 7, which are the valid positions for the second half of the list.

![](img/750b92790cdabe8df976962ba8bc905d_362_0.png)

It reverses the elements in the list.

Here is one solution. The basic idea is to move all odd elements to the end. Put one paper clip at the beginning of the list and one at the end. If the element at the first paper clip is odd, swap it with the one at the other paper clip and move that paper clip to the left. Otherwise, move the first paper clip to the right. Stop when the two paper clips meet.

Here is the pseudocode:

```
i = 0
j = length - 1
While (i < j)
    If (a[i] is odd)
        Swap elements at positions i and j.
        j--
    Else
        i++
```

Here is one solution. The idea is to remove all odd elements and move them to the end. The trick is to know when to stop. Nothing is gained by moving odd elements into the area that already contains moved elements, so we want to mark that area with another paper clip.

i = 0
moved = length

```
While i < moved
    If a[i] is odd
        Remove the element at position i and add it at the end.
        moved--
```

When you read inputs, you get to see values one at a time, and you can't peek ahead. Picking cards one at a time from a deck of cards simulates this process better than looking at a sequence of items, all of which are revealed.

When swapping, we make n / 2 swaps, each of which moves three values, for a total of 3n / 2 movements. If we use slices, we first need to copy each value into its slice (n moves), then move each value from the slices to the concatenated list (another n moves, for a total of 2n moves).

- 35. Taking a slice can be simulated by moving a sequence of coins. (That's not a perfect simulation since the slice copies the sequence, leaving the original in place.) You can play out the algorithm by moving the first half to a new place, then the second half behind it.
- 36. It creates a list of ROWS * COLUMNS zeroes, not a list of lists.
- 37. All elements of table are references to the same row. For example, if you set table[0][0] to 1, then table[1][0], table[2][0], and so on, are also 1.
- 38. You get the total number of gold, silver, and bronze medals in the competition. In our example, there are four of each.

```
39. for i in range(8) :
    for j in range(8) :
        board[i][j] = (i + j) % 2
```

```
40. board = [["", "", ""]] * 3
```

```
41. board[0][2] = "x"
```

```
42. board[0][0], board[1][1], board[2][2]
```
