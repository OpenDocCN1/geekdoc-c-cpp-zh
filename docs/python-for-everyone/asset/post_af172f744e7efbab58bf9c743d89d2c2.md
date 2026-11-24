
However, that loop is not appropriate for two reasons. First, it displays the unused 0 entry. We cannot simply iterate over the elements of the list if we want to skip that entry. We need a traditional count-controlled loop instead:

```
for i in range(1, len(counters)):
    print(counters[i])
```

This loop prints the counter values, but it doesn't quite match the sample output. We also want the corresponding face values:

```
for i in range(1, len(counters)):
    print("%2d: %4d" % (i, counters[i]))
```

## Step 3 Use functions to structure your program.

We will provide a function for each step:

- countInputs(sides)
- printCounters(counters)

The main function calls these

```
counters = countInputs(6)
printCounters(counters)
```

The countInputs function reads all inputs, increments the matching counters, and returns the list of counters. The printCounters function prints the value of the faces and counters, as already described.

## Step 4 Assemble and test the program.

The listing at the end of this section shows the complete program. There is one notable feature that we have not previously discussed. When updating a counter counters[value] = counters[value] + 1, we want to be sure that the user did not provide a wrong input which would cause a list bounds error. Therefore, we reject inputs that are < 1 or > sides.

The following table shows test cases and their expected output. To save space, we only show the counters in the output.

| Test Case | Expected Output | Comment |
|---|---|---|
| 1 2 3 4 5 6 | 1 1 1 1 1 1 | Each number occurs once. |
| 1 2 3 | 1 1 1 0 0 0 | Numbers that don't appear should have counts of zero. |
| 1 2 3 1 2 3 4 | 2 2 2 1 0 0 | The counters should reflect how often each input occurs. |
| (No input) | 0 0 0 0 0 0 | This is a legal input; all counters are zero. |
| 0 1 2 3 4 5 6 7 | Error | Each input should be between 1 and 6. |

Here's the complete program:

## ch06/dice.py

```
1 ##
2 # This program reads a sequence of die toss values and prints how many times
3 # each value occurred.
4 #
def main() :
    counters = countInputs(6)
    printCounters(counters)

# Reads a sequence of die toss values between 1 and sides (inclusive)
# and counts how frequently each of them occurs.
# @param sides the die's number of sides
# @return a list whose ith element contains the number of times the value i
# occurred in the input. The 0 element is unused.
def countInputs(sides) :
    counters = [0] * (sides + 1) # counters[0] is not used.
    print("Please enter values, Q to quit:")
    userInput = input("")
    while userInput.upper() != "Q" :
        value = int(userInput)
        # Increment the counter for the input value.
        if value >= 1 and value <= sides :
            counters[value] = counters[value] + 1
        else :
            print(value, "is not a valid input.")
        # Read the next value.
        userInput = input("")
    return counters

# Prints a table of die value counters.
# @param Counters a list of counters. counters[0] is not printed.
def printCounters(counters) :
    for i in range(1, len(counters)) :
        print("%2d: %4d" % (i, counters[i]))

# Start the program.
main()
```

## Program Run

```
Please enter values, Q to quit: 1
2
3
1
2
3
4
Q
1:  2
2:  2
3:  2
4:  1
5:  0
6:  0
```

## 6.6 Problem Solving: Discovering Algorithms by Manipulating Physical Objects

![](img/750b92790cdabe8df976962ba8bc905d_333_0.png)

In Section 6.5, you saw how to solve a problem by combining and adapting known operations and algorithms. But what do you do when you don't know how to apply the standard algorithms for your task? In this section, you will learn a technique for discovering algorithms by manipulating physical objects.

Consider the following task: You are given a list whose size is an even number, and you are to switch the first and the second half. For example, if the list contains the eight numbers

```
9 13 21 4 11 7 1 3
```

then you should change it to

```
11 7 1 3 9 13 21 4
```

Many students find it quite challenging to come up with an algorithm. They may know that a loop is required, and they may realize that elements should be inserted (Section 6.2.2) or swapped (Section 6.3.8), but they may not have sufficient intuition to draw diagrams, describe an algorithm, or write down pseudocode.

Use a sequence of coins, playing cards, or toys to visualize a list of values.

One useful technique for discovering an algorithm is to manipulate physical objects. Start by lining up some objects to denote a list. Coins, playing cards, or small toys are good choices. Here we arrange eight coins:

![](img/750b92790cdabe8df976962ba8bc905d_333_1.png)

Now let's step back and see what we can do to change the order of the coins. We can remove a coin (Section 6.2.4):

![](img/750b92790cdabe8df976962ba8bc905d_333_2.png)

We can insert a coin (Section 6.2.2):

![](img/750b92790cdabe8df976962ba8bc905d_333_3.png)

Or we can swap two coins (Section 6.3.8).

![](img/750b92790cdabe8df976962ba8bc905d_334_0.png)

Go ahead—line up some coins and try out these three operations right now so that you get a feel for them.

Now how does that help us with our problem, switching the first and the second half of the list?

Let's put the first coin into place, by swapping it with the fifth coin. However, as Python programmers, we will say that we swap the coins in positions 0 and 4:

![](img/750b92790cdabe8df976962ba8bc905d_334_1.png)

Next, we swap the coins in positions 1 and 5:

![](img/750b92790cdabe8df976962ba8bc905d_334_2.png)

Two more swaps, and we are done:

![](img/750b92790cdabe8df976962ba8bc905d_334_3.png)

Now an algorithm is becoming apparent:

```
i = 0
# ... (we'll think about that in a minute)
While (don't know yet)
  Swap elements at positions i and j
  i = i + 1
  j = j + 1
```

Where does the variable j start? When we have eight coins, the coin at position zero is moved to position 4. In general, it is moved to the middle of the list, or to position length / 2.

And how many iterations do we make? We need to swap all coins in the first half. That is, we need to swap length / 2 coins. The pseudocode is

```
i = 0
j = length / 2
While (i < length / 2)
  Swap elements at positions i and j
  i = i + 1
  j = j + 1
```

It is a good idea to make a walkthrough of the pseudocode (see Section 4.2). You can use paper clips to denote the positions of the variables i and j. If the walkthrough is successful, then we know that there was no “off-by-one” error in the pseudocode. Self Check 29 asks you to carry out the walkthrough, and Exercise P6.10 asks you to translate the pseudocode to Python. Exercise R6.26 suggests a different algorithm for switching the two halves of a list, by repeatedly removing and inserting coins.

> You can use paper clips as position markers or counters.

Many people find that the manipulation of physical objects is less intimidating than drawing diagrams or mentally evincing algorithms. Give it a try when you need to design a new algorithm!

Here is the complete program that implements our algorithm:

## ch06/swaphaves.py

```
1 ##
2 # This program implements an algorithm that swaps the first and second halves of a list.
3 #
4
5 def main() :
6    values = [ 9, 13, 21, 4, 11, 7, 1, 3]
7    i = 0
8    j = len(values) // 2
9    while i < len(values) // 2 :
10       swap(values, i, j)
11       i = i + 1
12       j = j + 1
13
14 print(values)
15
16 # Swaps the elements of a list at given positions.
17 # param a the list
18 # param i the first position
19 # param j the second position
20 #
def swap(a, i, j) :
    temp = a[i]
    a[i] = a[j]
    a[j] = temp

# Start the program.
main()
```

- 29. Walk through the algorithm that we developed in this section, using two paper clips to indicate the positions for i and j. Explain why there are no bounds errors in the pseudocode.

- 30. Take out some coins and simulate the following pseudocode, using two paper clips to indicate the positions for i and j.

  ```
  i = 0
  j = length - 1
  While i < j
      Swap elements at positions i and j.
      Increment i.
      Increment j.
  ```

  What does the algorithm do?

- 31. Consider the task of rearranging all elements in a list so that the even numbers come first. Otherwise, the order doesn't matter. For example, the list

  ```
  1 4 14 2 3 5 6 23
  ```

  could be rearranged to

  ```
  4 2 14 6 1 3 5 23
  ```

  Using coins and paperclips, discover an algorithm that solves this task by swapping elements, then describe it in pseudocode.

- 32. Discover an algorithm for the task of Self Check 31 that uses removal and insertion of elements instead of swapping.

- 33. Consider the algorithm in Section 4.5.3 that finds the largest element in a sequence of inputs—not the largest element in a list. Why is this algorithm better visualized by picking playing cards from a deck rather than arranging toy soldiers in a sequence?

![](img/750b92790cdabe8df976962ba8bc905d_336_0.png)

- 34. In Python, one can use the slice operator (Special Topic 6.2) to swap two halves of a list:

  ```
  n = len(values)
  values = values[n // 2:] + values[:n // 2]
  ```

  Compare the number of elements moved using this approach versus the one used in Section 6.6.

- 35. How might you discover the solution to Self Check 34 by manipulating physical objects?
