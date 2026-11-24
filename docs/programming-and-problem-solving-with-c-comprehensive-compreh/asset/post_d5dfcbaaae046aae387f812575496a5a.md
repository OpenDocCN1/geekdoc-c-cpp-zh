
![](img/bd41361c8cd4e736eeb035c1237fbe0f_923_0.png)

### FIGURE 13.9C and D

| item | first | last | middle | data[middle] | Termination of Loop |
|---|---|---|---|---|---|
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
| | 11 | 10 | | | last < first found = false |

Notice in this table that whether we searched for 106, 400, or 406, the loop never executed more than four times. In fact, it never executes more than four times in a list of 11 components because the list is being cut in half each time through the loop. The following table compares a sequential search and a binary search in terms of the average number of iterations needed to find an item.

| | Average Number of Iterations |
|---|---|
| Length of List | Sequential Search | Binary Search |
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
bool SortedList::IsThere (ItemType item) const
// Calls helper function BinarySearch to look for item
{
    bool found;
    int position;
    BinarySearch(item, found, position);
    return found;
}
```

The body of IsThere calls BinarySearch, obtaining the result of the search in the variables found and position. Like the children's game of Pass It On, IsThere receives the value of found from BinarySearch and simply passes it on to the client (via Return statement). The body of IsThere is not interested in where the item was found, so it ignores the value returned in the position argument. Why did we include this third argument when we designed BinarySearch? The answer is that the Delete operation, which we look at next, calls BinarySearch and does use the position argument.

## Deletion

In the List class's Delete function, we deleted an item by moving up the last component in the list to fill the deleted item's position. Although this algorithm is fine for unsorted lists, it won't work for sorted lists. Moving the last component to an arbitrary position in the list is almost certain to disturb the sorted order of the components. Instead, we need a new algorithm for sorted lists.

Let's call BinarySearch to tell us the position of the item to be deleted. Then we can "squeeze out" the deleted item by shifting up all the remaining array elements by one position:

- If found
- Shift remainder of list up
- Decrement length

The algorithm for Shift List Up is

| Set data[position] | = data[position+1] |
| Set data[position+1] | = data[position+2] |
| . | . |
| . | . |
| . | . |

Here is the coded version of this algorithm:

```
void SortedList::Delete( ItemType item)
// Calls helper function BinarySearch to find if the item is in the list
// and the index position if there
{
    bool found;    // True if item is found
    int position;  // Position of item, if found
    int index;     // Index and loop control variable

    BinarySearch(item, found, position);

    if (found)
    {
        // Shift data[position..length-1] up one position
        for (index = position; index < length - 1; index++)
            data[index] = data[index+1];
        length--;
    }
}
```

Here is a similar client program that reads words, rather than numbers:

```
//********************************************************************
//  This program inputs a file of words, stores the words, removing
//  duplicates, and prints the list.
//********************************************************************
#include <iostream>       // For file I/O
#include "SortedList.h"   // For List class

using namespace std;

int main()
{
    SortedList words;     // List of words
    string oneWord;       // One word
    ifstream inData;      // File of temperature readings
    ofstream outData;     // Output file

    inData.open("words.dat");
    if (!inData)
    {
        outData << "Can't open file words.dat" << endl;
        return 1;
    }

    outData.open("words.ans");
    inData >> oneWord;    // Get a word
    while (inData && !words.IsFull())
    {
        if (!words.IsThere(oneWord))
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

```
typedef int ItemType;       // Type of each component
```

to

```
using namespace std;
typedef string ItemType;
```

// Type of each component

- Input (words.dat)
- red
- blue
- yellow
- brown
- black
- pink
- green
- black
- orange
- white
- black
- pink
- brown
- violet
- crimson
- rose
- rose

- Output (words.ans)
- 12 unique words.
- black
- blue
- brown
- crimson
- green
- orange
- pink
- red
- rose
- violet
- white
- yellow

## THEORETICAL FOUNDATIONS

### Complexity of Searching and Sorting

![](img/bd41361c8cd4e736eeb035c1237fbe0f_928_0.png)

We introduced Big-O notation in Chapter 6 as a way of comparing the work done by different algorithms. Let's apply it to the algorithms that we've developed in this chapter and see how they compare with each other. In each algorithm, we start with a list containing some number of values, N.

In the worst case, our List::IsThere function scans all N values to locate an item. Thus, it requires N steps to execute. On average, List::IsThere takes roughly N/2 steps to find an item; however, recall that in Big-O notation, we ignore constant factors (as well as lower-order terms). Thus function List::IsThere is an order N—that is, an O(N)—algorithm.

The alternative version of IsThere is also an O(N) algorithm because even though we saved a comparison on each loop iteration, the same number of iterations is performed. However, making the loop more efficient without changing the number of iterations decreases the constant (the number of steps) that N is multiplied by in the algorithm's work formula. Thus the alternative version of function List::IsThere is said to be a constant factor faster than List::IsThere.

What about the algorithm we presented for a sequential search in a sorted list? The number of iterations is decreased for the case in which the item is missing from the list. However, all we have done is take a case that would require N steps and reduce its time, on average, to N/2 steps. Therefore, this algorithm is also O(N).

Now consider BinarySearch. In the worst case, it eliminates half of the remaining list components on each iteration. Thus the worst-case number of iterations is equal to the number of times N must be divided by 2 to eliminate all but one value. This number is computed by taking the logarithm, base 2, of N (written log2 N). Here are some examples of log2 N for different values of N:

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

As you can see, for a list of more than 1 billion values, BinarySearch takes only 30 iterations. It is definitely the best choice for searching large lists. Algorithms such as BinarySearch are said to be of logarithmic order.

Now let's turn to sorting. Function Sort contains nested For loops. The total number of iterations is the product of the iterations performed by the two loops. The outer loop executes N - 1 times. The inner loop also starts out executing N - 1 times, but steadily decreases until it performs just one iteration: The inner loop executes N/2 iterations. The total number of iterations is thus (N - 1) x N / 2

Ignoring the constant factor and lower-order term, this is N^2 iterations, and Sort is an O(N^2) algorithm. Whereas BinarySearch takes only 30 iterations to search a sorted array of 1 billion values, putting the array into order takes Sort approximately 1 billion times 1 billion iterations!
