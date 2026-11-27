
// Get an employee ID number to search for.
cout << "Enter the Employee ID you wish to search for: ";
cin >> empID;

// Search for the ID number in the array.
results = binarySearch(tests, 0, SIZE - 1, empID);

// Display the results of the search.
if (results == -1)
   cout << "That number does not exist in the array.\n";
else
{
   cout << "That ID is found at element " << results;
   cout << " in the array\n";
}
return 0;

/********************************************************************
 * The binarySearch function performs a recursive binary search *
 * on a range of elements of an integer array passed into the *
 * parameter array. The parameter first holds the subscript of *
 * the range's starting element, and last holds the subscript *
 * of the range's last element. The parameter value holds the *
 * search value. If the search value is found, its array *
 * subscript is returned. Otherwise, -1 is returned indicating *
 * the value was not in the array. *
 ********************************************************************/

int binarySearch(int array[], int first, int last, int value)
{
   int middle; // Midpoint of search

   if (first > last)
      return -1;

   middle = (first + last) / 2;
   if (array[middle] == value)
      return middle;
   if (array[middle] < value)
      return binarySearch(array, middle+1, last, value);
   else
      return binarySearch(array, first, middle-1, value);
}
```

Program Output with Example Input Shown in Bold
Enter the Employee ID you wish to search for: 521 [Enter]
That ID is found at element 17 in the array

## 19.7 The Towers of Hanoi

**CONCEPT:** The repetitive steps involved in solving the Towers of Hanoi game can be easily implemented in a recursive algorithm.

The Towers of Hanoi is a mathematical game that is often used in computer science textbooks to illustrate the power of recursion. The game uses three pegs and a set of discs with holes through their centers. The discs are stacked on one of the pegs as shown in Figure 19-4.

## Figure 19-4 The pegs and discs in the Towers of Hanoi game

![](img/cb50af9c16179642c9b2f83307a76847_1149_0.png)

Notice that the discs are stacked on the leftmost peg, in order of size with the largest disc at the bottom. The game is based on a legend in which a group of monks in a temple in Hanoi have a similar set of pegs with 64 discs. The job of the monks is to move the discs from the first peg to the third peg. The middle peg can be used as a temporary holder. Furthermore, the monks must follow these rules while moving the discs:

- Only one disc may be moved at a time.
- A disc cannot be placed on top of a smaller disc.
- All discs must be stored on a peg except while being moved.

According to the legend, when the monks have moved all of the discs from the first peg to the last peg, the world will come to an end.

To play the game, you must move all of the discs from the first peg to the third peg, following the same rules as the monks. Let’s look at some example solutions to this game, for different numbers of discs. If you only have one disc, the solution to the game is simple: move the disc from peg 1 to peg 3. If you have two discs, the solution requires three moves:

- Move disc 1 to peg 2.
- Move disc 2 to peg 3.
- Move disc 1 to peg 3.

Notice that this approach uses peg 2 as a temporary location. The complexity of the moves continues to increase as the number of discs increases. To move three discs requires the seven moves shown in Figure 19-5.

## Figure 19-5

![](img/cb50af9c16179642c9b2f83307a76847_1150_0.png)

The following statement describes the overall solution to the problem:

> *Move n discs from peg 1 to peg 3 using peg 2 as a temporary peg.*

The following algorithm can be used as the basis of a recursive function that simulates the solution to the game. Notice that in this algorithm we use the variables A, B, and C to hold peg numbers.

```
To move n discs from peg A to peg C, using peg B as a temporary peg.
If n > 0 Then
    Move n - 1 discs from peg A to peg B, using peg C as a temporary peg.
    Move the remaining disc from the peg A to peg C.
    Move n - 1 discs from peg B to peg C, using peg A as a temporary peg.
End If
```

The base case for the algorithm is reached when there are no more discs to move. The following code is for a function that implements this algorithm. Note that the function does not actually move anything, but displays instructions indicating all of the disc moves to make.

```
void moveDiscs(int num, int fromPeg, int toPeg, int tempPeg)
{
   if (num > 0)
   {
      moveDiscs(num - 1, fromPeg, tempPeg, toPeg);
      cout << "Move a disc from peg " << fromPeg
           << " to peg " << toPeg << endl;
      moveDiscs(num - 1, tempPeg, toPeg, fromPeg);
   }
}
```

This function accepts arguments into the following three parameters:

- num The number of discs to move.
- fromPeg The peg to move the discs from.
- toPeg The peg to move the discs to.
- tempPeg The peg to use as a temporary peg.

If num is greater than 0, then there are discs to move. The first recursive call is

```
moveDiscs(num - 1, fromPeg, tempPeg, toPeg);
```

This statement is an instruction to move all but one disc from fromPeg to tempPeg, using toPeg as a temporary peg. The next statement is

```
cout << "Move a disc from peg " << fromPeg
     << " to peg " << toPeg << endl;
```

This simply displays a message indicating that a disc should be moved from fromPeg to toPeg. Next, another recursive call is executed:

```
moveDiscs(num - 1, tempPeg, toPeg, fromPeg);
```

This statement is an instruction to move all but one disc from tempPeg to toPeg, using fromPeg as a temporary peg. Program 19-10 demonstrates this function.

## Program 19-10

```
1 // This program displays a solution to the Towers of
2 // Hanoi game.
3 #include <iostream>
4 using namespace std;
5
6 // Function prototype
7 void moveDiscs(int, int, int, int);
8
9 int main()
10 {
11    const int NUM_DISCS = 3; // Number of discs to move
12    const int FROM_PEG = 1; // Initial "from" peg
13    const int TO_PEG = 3; // Initial "to" peg
14    const int TEMP_PEG = 2; // Initial "temp" peg
15
// Play the game.
moveDiscs(NUM_DISCS, FROM_PEG, TO_PEG, TEMP_PEG);
cout << "All the pegs are moved!\n";
return 0;
}
//******************************************************************
// The moveDiscs function displays a disc move in
// the Towers of Hanoi game.
// The parameters are:
// num The number of discs to move.
// fromPeg The peg to move from.
// toPeg The peg to move to.
// tempPeg The temporary peg.
//******************************************************************
void moveDiscs(int num, int fromPeg, int toPeg, int tempPeg)
{
   if (num > 0)
   {
      moveDiscs(num - 1, fromPeg, tempPeg, toPeg);
      cout << "Move a disc from peg " << fromPeg
           << " to peg " << toPeg << endl;
      moveDiscs(num - 1, tempPeg, toPeg, fromPeg);
   }
}
```

## Program Output

Move a disc from peg 1 to peg 3
Move a disc from peg 1 to peg 2
Move a disc from peg 3 to peg 2
Move a disc from peg 1 to peg 3
Move a disc from peg 2 to peg 1
Move a disc from peg 2 to peg 3
Move a disc from peg 1 to peg 3
All the pegs are moved!

## 19.8 Focus on Problem Solving and Program Design: The QuickSort Algorithm

CONCEPT: The QuickSort algorithm uses recursion to efficiently sort a list.

The QuickSort algorithm is a popular general-purpose sorting routine developed in 1960 by C.A.R. Hoare. It can be used to sort lists stored in arrays or linear linked lists. It sorts a list by dividing it into two sublists. Between the sublists is a selected value known as the pivot. This is illustrated in Figure 19-6.

## Figure 19-6

![](img/cb50af9c16179642c9b2f83307a76847_1153_0.png)

Notice in the figure that sublist 1 is positioned to the left of (before) the pivot, and sublist 2 is positioned to the right of (after) the pivot. Once a pivot value has been selected, the algorithm exchanges the other values in the list until all the elements in sublist 1 are less than the pivot, and all the elements in sublist 2 are greater than the pivot.

Once this is done, the algorithm repeats the procedure on sublist 1, and then on sublist 2. The recursion stops when there is only one element in a sublist. At that point the original list is completely sorted.

The algorithm is coded primarily in two functions: quickSort and partition. quickSort is a recursive function. Its pseudocode is shown here:

```
quickSort:
If Starting Index < Ending Index
    Partition the List around a Pivot.
    quickSort Sublist 1.
    quickSort Sublist 2.
End If.
```

Here is the C++ code for the quickSort function:

```
void quickSort(int set[], int start, int end)
{
    int pivotPoint;

    if (start < end)
    {
        // Get the pivot point.
        pivotPoint = partition(set, start, end);
        // Sort the first sublist.
        quickSort(set, start, pivotPoint - 1);
        // Sort the second sublist.
        quickSort(set, pivotPoint + 1, end);
    }
}
```

This version of quickSort works with an array of integers. Its first argument is the array holding the list that is to be sorted. The second and third arguments are the starting and ending subscripts of the list.

The subscript of the pivot element is returned by the partition function. partition not only determines which element will be the pivot, but also controls the rearranging of the
