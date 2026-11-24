
![](img/072322c3be4443731901ac3fb2a79d1a_715_0.png)

## FIGURE 13.9a and b Code Walk-Through of BinarySearch Function (Item is 13)

Let's do a code walk-through of the binary search algorithm. The value being searched for is 24. FIGURE 13.9a shows the values of first, last, and middle during the first iteration. In this iteration, 24 is compared with 103, the value in data[middle]. Because 24 is less than 103, last becomes middle-1 and first stays the same. FIGURE 13.9b shows the situation during the second iteration. This time, 24 is compared with 72, the value in data[middle]. Because 24 is less than 72, last becomes middle-1 and first again stays the same.

In the third iteration (FIGURE 13.9c), middle and first are both 0. The value 24 is compared with 12, the value in data[middle]. Because 24 is greater than 12, first becomes middle+1. In the fourth iteration (FIGURE 13.9d), first, last, and middle are all the same. Again, 24 is compared with the value in data[middle]. Because 24 is less than 64, last becomes middle-1. Now that last is less than first, the process stops; found is false.

The binary search is the most complex algorithm that we have examined so far. The following table shows first, last, middle, and data[middle] for searches of the values 106, 400, and 406, using the same data as in the previous example. Examine the results in this table carefully.

![](img/072322c3be4443731901ac3fb2a79d1a_716_0.png)
![](img/072322c3be4443731901ac3fb2a79d1a_716_1.png)

## FIGURE 13.9c and d (continued)

| item | first | last | middle | data[middle] | Termination of Loop |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 106 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 6 | 7 | 6 | 106 | found = true |
| 400 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 9 | 10 | 9 | 300 | |
| | 10 | 10 | 10 | 400 | found = true |
| 406 | 0 | 10 | 5 | 103 | |
| | 6 | 10 | 8 | 200 | |
| | 9 | 10 | 9 | 300 | |
| | 10 | 10 | 10 | 400 | |
| | 11 | 10 | | | last < first |

Notice in this table that whether we searched for 106, 400, or 406, the loop never executed more than four times. In fact, it never executes more than four times in a list of 11 components because the list is being cut in half each time through the loop. The following table compares a sequential search and a binary search in terms of the average number of iterations needed to find an item.

| Length of List | Average Number of Iterations | |
|---|---|---|
| | Sequential Search | Binary Search |
| 10 | 5.5 | 2.9 |
| 100 | 50.5 | 5.8 |
| 1000 | 500.5 | 9.0 |
| 10,000 | 5000.5 | 12.4 |

If the binary search is so much faster, why not use it all the time? It certainly is faster in terms of the number of times through the loop, but more computations are performed within the binary search loop than in the other search algorithms. Thus, if the number of components in the list is small (say, fewer than 20 items), a sequential search algorithm is faster because it performs less work at each iteration. As the number of components in the list increases, the binary search algorithm becomes relatively more efficient. Remember, however, that the binary search requires the list to be sorted, and sorting takes time. Keep three factors in mind when you are deciding which search algorithm to use:

- 1. The length of the list to be searched
- 2. Whether the list is already sorted
- 3. The number of times the list is to be searched

Given the BinarySearch function (a private member of the SortedList class), it's easy to implement the IsThere function (a public member of the class).

```
bool SortedList::IsThere(ItemType item) const
// Calls helper function BinarySearch to look for item
{
    bool found;
    int position;    // Not used but required for BinarySearch
    BinarySearch(item, found, position);
    return found;
}
```

The body of IsThere calls BinarySearch, obtaining the result of the search in the variables found and position. Like the children's game of Pass It On, IsThere receives the value of found from BinarySearch and simply passes it on to the client (via the Return statement). The body of IsThere is not interested in where the item was found, so it ignores the value returned in the position argument. Why did we include this third argument when we designed BinarySearch? The answer is that the Delete operation, which we look at next, calls BinarySearch and does use the position argument.

## Deletion

In the List class's Delete function, we deleted an item by moving up the last component in the list to fill the deleted item's position. Although this algorithm is fine for unsorted lists, it won't work for sorted lists. Moving the last component to an arbitrary position in the list is almost certain to disturb the sorted order of the components. Instead, we need a new algorithm for sorted lists.

Let's call BinarySearch to tell us the position of the item to be deleted. Then we can “squeeze out” the deleted item by shifting up all the remaining array elements by one position:

```
If found
    Shift remainder of list up
    Decrement length
```

The algorithm for Shift List Up is

```
Set data[position] = data[position+1]
Set data[position+1] = data[position+2]
.
.
.
```

Here is the coded version of this algorithm:

```
void SortedList::Delete (ItemType item)
// Calls helper function BinarySearch to find if the item is in the list
// and the index position if there
{
    bool found; // True if item is found
    int position; // Position of item, if found
    int index; // Index and loop control variable

    BinarySearch(item, found, position);

    if (found)
    {
    // Shift data[position..length-1] up one position
    // for (index = position; index < length - 1; index++)
    data[index] = data[index+1];
    length--;
    }
}
```

Here is a similar client program that reads words, rather than numbers:

![](img/072322c3be4443731901ac3fb2a79d1a_718_0.png)

```
outData.open("words.ans");
inData >> oneWord; // Get a word
while (inData && !words.IsFull())
{
    if (words.IsThere(oneWord))
    words.Insert(oneWord);
    inData >> oneWord;
}
// Output original list
// Set up for an iteration
outData << words.GetLength() << " unique words." << endl;
while (words.HasNext())
{
    oneWord = words.GetNextItem();
    outData << oneWord << endl;
}
inData.close();
outData.close();
return 0;
}
```

The only change necessary in the SortedList class was from
typedef int ItemType; // Type of each component
to
using namespace std;
typedef string ItemType; // Type of each component

![](img/072322c3be4443731901ac3fb2a79d1a_719_0.png)
![](img/072322c3be4443731901ac3fb2a79d1a_719_1.png)

## THEORETICAL FOUNDATIONS

### Complexity of Searching and Sorting

![](img/072322c3be4443731901ac3fb2a79d1a_720_0.png)

We introduced Big-O notation in Chapter 6 as a way of comparing the work done by different algorithms. Let's apply it to the algorithms that we've developed in this chapter and see how they compare with each other. In each algorithm, we start with a list containing some number of values, N.

In the worst case, our `List::IsThere` function scans all N values to locate an item. Thus, it requires N steps to execute. On average, `List::IsThere` takes roughly N/2 steps to find an item; however, recall that in Big-O notation, we ignore constant factors (as well as lower-order terms). Thus function `List::IsThere` is an order N—that is, an O(N)—algorithm.

The alternative version of `IsThere` is also an O(N) algorithm because even though we saved a comparison on each loop iteration, the same number of iterations is performed. However, making the loop more efficient without changing the number of iterations decreases the constant (the number of steps) that N is multiplied by in the algorithm's work formula. Thus the alternative version of function `List::IsThere` is said to be a constant factor faster than `List::IsThere`.

What about the algorithm we presented for a sequential search in a sorted list? The number of iterations is decreased for the case in which the item is missing from the list. However, all we have done is take a case that would require N steps and reduce its time, on average, to N/2 steps. Therefore, this algorithm is also O(N).

Now consider `BinarySearch`. In the worst case, it eliminates half of the remaining list components on each iteration. Thus the worst-case number of iterations is equal to the number of times N must be divided by 2 to eliminate all but one value. This number is computed by taking the logarithm, base 2, of N (written log2 N). Here are some examples of log2 N for different values of N:

| N | Log2 N |
|---|---|
| 2 | 1 |
| 4 | 2 |
| 8 | 3 |
| 16 | 4 |
| 32 | 5 |
| 1024 | 10 |
| 32,768 | 15 |
| 1,048,576 | 20 |
| 33,554,432 | 25 |
| 1,073,741,824 | 30 |

As you can see, for a list of more than 1 billion values, `BinarySearch` takes only 30 iterations. It is definitely the best choice for searching large lists. Algorithms such as `BinarySearch` are said to be of logarithmic order.
