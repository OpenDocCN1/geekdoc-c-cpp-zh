
- 3. There is no provision for stopping the recursion. When a number < 10 isn't 8, then the function should return False and stop.

```
4. def pow2(n) :
    if n == 0 :
        return 1
    else :
        return 2 * pow2(n - 1)
```

- 5. mystery(4) calls mystery(3)
- mystery(3) calls mystery(2)
- mystery(2) calls mystery(1)
- mystery(1) calls mystery(0)
- mystery(0) returns 0.
- mystery(1) returns 0 + 1 * 1 = 1
- mystery(2) returns 1 + 2 * 2 = 5
- mystery(3) returns 5 + 3 * 3 = 14
- mystery(4) returns 14 + 4 * 4 = 30

- 6. In this problem, any decomposition will work fine. We can remove the first or last character and then remove punctuation marks from the remainder. Or we can break the string in two substrings, and remove punctuation marks from each.

- 7. If the last character is a punctuation mark, then you simply return the shorter string with punctuation marks removed. Otherwise, you reattach the last character to that result and return it.

- 8. The simplest input is the empty string. It contains no punctuation marks, so you simply return it.

- 9. If str is empty, return str.
- last = last letter in str
- simplerResult = removePunctuation(
-     str with last letter removed)
- If last is a punctuation mark
-     Return simplerResult.
- Else
-     Return simplerResult + last.

- 10. Only one function can have a given name. In order to separate the two, one has to be called by a different name. Here we chose substringIsPalindrome because it is testing a substring.

- 11. When start > end, that is, when the investigated string is either empty or has length 1.

- 12. The function sumHelper(a, start) adds a[start] and sumHelper(a, start + 1).

- 13. sum(a) can compute a[0] + sum(a[1:]). But it is inefficient to make a slice of the list in each step.

- 14. The loop is slightly faster. It is even faster to simply compute width * (width + 1) / 2.

- 15. No, the recursive solution is about as efficient as the iterative approach. Both require n - 1 multiplications to compute n!.

- 16. The recursive algorithm performs about as well as the loop. Unlike the recursive Fibonacci algorithm, this algorithm doesn't call itself again on the same input. For example, the sum of the list [1, 4, 9, 16, 25, 36, 49, 64] is computed as the sum of [1, 4, 9, 16] and [25, 36, 49, 64], then as the sums of [1, 4], [9, 16], [25, 36], and [49, 64], which can be computed directly.

- 17. They are b followed by the six permutations of eat, e followed by the six permutations of bat, a followed by the six permutations of bet, and t followed by the six permutations of bea.

- 18. Change if len(word) == 0 to if len(word) <= 1, because a word with a single letter is also its sole permutation.

- 19. An iterative solution would have a loop whose body computes the next permutation from the previous ones. But there is no obvious mechanism for getting the next permutation. For example, if you already found permutations eat, eta, and aet, it is not clear how you use that information to get the next permutation. Actually, there is an ingenious mechanism for doing just that, but it is far from obvious—see Exercise P11.15.

- 20. We want to check whether any queen[i] attacks any queen[j], but attacking is symmetric. That is, we can choose to compare only those for which i < j (or, alternatively, those for which i > j). We don't want to call the attacks function when i equals j; it would return true.

- 21. One solution:

![](img/750b92790cdabe8df976962ba8bc905d_617_0.png)

- 22. Two solutions: The one from Self Check 21, and its mirror image.

- 23. Factors are combined by multiplicative operators (* and /); terms are combined by additive operators (+, -). We need both so that multiplication can bind more strongly than addition.

- 24. To handle parenthesized expressions, such as 2+3*(4+5). The subexpression 4+5 is handled by a recursive call to expression.

- 25. The expression function raises an exception when tries to add 3+* because the asterisk was included in the tokens list as if it were a number:

## CHAPTER 12

## SORTING AND SEARCHING

![](img/750b92790cdabe8df976962ba8bc905d_620_0.png)

### CHAPTER GOALS

- To study several sorting and searching algorithms
- To appreciate that algorithms for the same task can differ widely in performance
- To understand big-Oh notation
- To estimate and compare the performance of algorithms
- To write code to measure the running time of a program

### CHAPTER CONTENTS

- 12.1 SELECTION SORT 598
- 12.2 PROFILING THE SELECTION SORT ALGORITHM 600
- 12.3 ANALYZING THE PERFORMANCE OF THE SELECTION SORT ALGORITHM 602
- Special Topic 12.1: Oh, Omega, and Theta 604
- Special Topic 12.2: Insertion Sort 605
- 12.4 MERGE SORT 606
- 12.5 ANALYZING THE MERGE SORT ALGORITHM 609
- Special Topic 12.3: The Quicksort Algorithm 611
- Computing & Society 12.1: The First Programmer 613

- 12.6 SEARCHING 614
- 12.7 PROBLEM SOLVING: ESTIMATING THE RUNNING TIME OF AN ALGORITHM 617
- Programming Tip 12.1: Searching and Sorting 622
- Special Topic 12.4: Comparing Objects 623
- Worked Example 12.1: Enhancing the Insertion Sort Algorithm 623

![](img/750b92790cdabe8df976962ba8bc905d_621_0.png)

One of the most common tasks in data processing is sorting. For example, a list of employees often needs to be displayed in alphabetical order or sorted by salary. In this chapter, you will learn several sorting methods as well as techniques for comparing their performance. These techniques are useful not just for sorting algorithms, but also for analyzing other algorithms.

Once a list of elements is sorted, one can rapidly locate individual elements. You will study the binary search algorithm that carries out this fast lookup.

### 12.1 Selection Sort

In this section, we show you the first of several sorting algorithms. A sorting algorithm rearranges the elements of a collection so that they are stored in sorted order. To keep the examples simple, we will discuss how to sort a list of integers before going on to sorting strings or more complex data. Consider the following list values:

```
[0] [1] [2] [3] [4]
11 9 17 5 12
```

> The selection sort algorithm sorts a list by repeatedly finding the smallest element and moving it to a sorted tail region unsorted tail region and moving it to the front.

An obvious first step is to find the smallest element. In this case the smallest element is 5, stored in values[3]. We should move the 5 to the beginning of the list. Of course, there is already an element stored in values[0], namely 11. Therefore we cannot simply move values[3] into values[0] without moving the 11 somewhere else. We don't yet know where the 11 should end up, but we know for certain that it should not be in values[0]. We simply get it out of the way by swapping it with values[3]:

```
[0] [1] [2] [3] [4]
5 9 17 11 12
```

Now the first element is in the correct place. The darker color in the figure indicates the portion of the list that is already sorted.

![](img/750b92790cdabe8df976962ba8bc905d_621_1.png)

In selection sort, pick the smallest element and swap it with the first one. Pick the smallest element of the remaining ones and swap it with the next one, and so on.

Next we take the minimum of the remaining entries values[1] ... values[4]. That minimum value, 9, is already in the correct place. We don't need to do anything in this case and can simply extend the sorted area by one to the right:

![](img/750b92790cdabe8df976962ba8bc905d_622_0.png)

Repeat the process. The minimum value of the unsorted region is 11, which needs to be swapped with the first value of the unsorted region, 17:

![](img/750b92790cdabe8df976962ba8bc905d_622_1.png)

Now the unsorted region is only two elements long, but we keep to the same successful strategy. The minimum value is 12, and we swap it with the first value, 17:

![](img/750b92790cdabe8df976962ba8bc905d_622_2.png)

That leaves us with an unprocessed region of length 1, but of course a region of length 1 is always sorted. We are done.

This algorithm will sort any list of integers. If speed were not an issue, or if there simply were no better sorting method available, we could stop the discussion of sorting right here. As the next section shows, however, this algorithm, while entirely correct, shows disappointing performance when run on a large data set.

Special Topic 12.2 discusses insertion sort, another simple sorting algorithm.

```
ch12/selectionsort.py

##
# The selectionSort function sorts a list using the selection sort algorithm.
#
# Sorts a list, using selection sort.
# @param values the list to sort
#
def selectionSort(values) :
    for i in range(len(values)) :
        minPos = minimumPosition(values, i)
        temp = values[i]      # Swap the two elements
        values[i] = values[minPos]
        values[minPos] = temp

# Finds the smallest element in a tail range of the list.
# @param values the list to sort
# @param start the first position in values to compare
# @return the position of the smallest element in the
#         values[start] ... values[len(values) - 1]
def minimumPosition(values, start) :
    minPos = start
    for i in range(start + 1, len(values)) :
        if values[i] < values[minPos] :
            minPos = i
    return minPos
```
