
this occurs and the line has no =, low does not increment. If arr[high] is smaller than the pivot, then high does not decrement. As a result, neither low nor high change and the recursive call does not end because low < high is always true.

If the original array is already sorted, then the first element is always the smallest part (1) is empty. As a result, the algorithm does not take advantage of transitivity. Some implementations of quick sort randomly select one array element for the pivot, instead of the first. Using a randomly selected element for the pivot reduces the chance of the pivot being the smallest element.

## 16.3 Permutations and Combinations

Permutation means selecting distinct objects and the orders matter. Suppose there are four distinct objects: A, B, C, and D. There are four ways to select the first object: A, B, C, or D. After the first object is selected, three objects are available for the second object. Then, two objects are available. After selecting three objects, only one is available. There are 4 x 3 x 2 x 1 = 24 ways to select four objects as shown in Table 16.1. The first column selects A as the first object, the second column selects B as the first object.

TABLE 16.1: Twenty four ways to select four objects.

| ABCD | ABDC | CABD | DABC |
| :--- | :--- | :--- | :--- |
| ABDC | BADC | CADB | DACB |
| ACDB | BCAD | CBAD | DBAC |
| ADBC | BCDA | CBDA | DBCA |
| ADCB | BDAC | CDAB | DCAB |
| ADCB | BDCA | CDBA | DCBA |

Permutations can be generated using recursion with the following method. Swap the first item with any of the later locations, and then swap the second item with any of the later locations, and so on. The first item, A, may appear in the first, second, third, or fourth location. Every time A moves, it is swapped with the item originally at that location. The second item, B, may also appear in the first, second, third, or fourth column.

```c
// CH16:permute.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
void printArray(int * arr, int length)
{
  int ind;
  for (ind = 0; ind < length - 1; ind ++)
  { printf("%c ", arr[ind]); }
  printf("%c\n", arr[length - 1]);
}
void swap(int * a, int * b)
{
  int s = * a;
  * a = * b;
  * b = s;
}
void permuteHelp(int * arr, int ind, int num)
{
  if (ind == num)
  {
    printArray(arr, ind);
    return;
  }
  int loc; // destination of arr[ind]
  for (loc = ind; loc < num; loc ++)
  {
    swap(& arr[ind], & arr[loc]);
    permuteHelp(arr, ind + 1, num);
    swap(& arr[ind], & arr[loc]); // swap back
  }
}
void permute(int * arr, int num)
{
  permuteHelp(arr, 0, num);
}
int main(int argc, char * argv[])
{
  if (argc != 2)
  { return EXIT_FAILURE; }
  int num = (int) strtol(argv[1], NULL, 10);
  if (num <= 0)
  { return EXIT_FAILURE; }
  int * arr;
  arr = malloc(sizeof(int) * num);
  for (ind = 0; ind < num; ind ++)
  {
    arr[ind] = ind + 'A'; // elements are 'A', 'B', ...
    permute(arr, num);
    free (arr);
    return EXIT_SUCCESS;
  }
}
```

Lines 26–31 are the core that generates the permutations. To understand how this works, please check the number of iterations generated. When ind is 0, the loop iterates num times. When ind is 1, the loop iterates num – 1 times. When ind is 2, the loop iterates num – 2 times. Finally, when ind is num – 1, the loop iterates only once. This problem will iterate num × (num – 1) × (num – 2) ... 1 = num! times.

TABLE 16.2: Six ways to select two out of four objects. This is a combination problem and the order does not matter: A B is the same as B A.

| AB | AC | AD | BC | BD | CD |
|---|---|---|---|---|---|

This is the number of permutations for num items. At line 28, loc starts at ind. When loc is ind, line 30 keeps the first element at the original location. Without this line, the first element will not stay in the original location. For example, if A is the first element, and loc starts at ind + 1, then A is always moved away from the first location, and no generated permutation will begin with A. As a result, the program will fail to generate all possible permutations.

Combination is a related but different problem. Combination selects one or more from a list of distinct objects without considering the orders. Suppose we want to select two objects from A, B, C, and D objects. Selecting A and B is the same as selecting B and A. Table 16.2 shows six ways to select two objects. An array is used to store whether a particular item is selected or not. For example, if arr[0] is 0, A is not selected. If arr[0] is 1, then A is selected. If arr[2] is 0, then C is not selected. If arr[2] is 1, then C is selected.

```c
// CH16:combine.c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

void printArray(int * arr, int length)
{
    int ind;

    for (ind = 0; ind < length; ind ++)
    {
        if (arr[ind] == 1)
        { printf("%c ", ind + 'A'); }
    }
    printf("\n");
}

// arr: array storing whether an element is selected or not
// ind: index of the item being decided on whether it is selected
// num: the total number of items
// toselect: the number of items to be selected
// selected: the number of items already selected
void combineHelp(int * arr, int ind, int num, int toselect, int selected)
{
    if (selected == toselect) // select enough items
    {
        printArray(arr, num);
        return;
    }

    if (ind == num) // end of array, no more item to select
    { return; }

    // select this element
    arr[ind] = 1;
    combineHelp(arr, ind + 1, num, toselect, selected + 1);

    // do not select this element
    arr[ind] = 0;
    combineHelp(arr, ind + 1, num, toselect, selected);
}

void combine(int * arr, int len, int toselect)
{
    combineHelp(arr, 0, len, toselect, 0);
}

int main(int argc, char * argv[])
{
    if (argc != 3)
    {
        return EXIT_FAILURE; // need two numbers
    }
    int num = (int) strtol(argv[1], NULL, 10);
    if (num <= 0)
    { return EXIT_FAILURE; }
    int toselect = (int) strtol(argv[2], NULL, 10);
    if ((toselect <= 0) || (toselect > num))
    { return EXIT_FAILURE; }
    int * arr;
    arr = malloc(sizeof(int) * num);
    int ind;
    for (ind = 0; ind < num; ind ++)
    { arr[ind] = 0; }
    combine(arr, num, toselect);
    free(arr);
    return EXIT_SUCCESS;
}
```

When selected equals toselect, enough items have been selected and the selected items are printed. When ind equals num, no more items are available for selection. Line 30 selects the item and one is added to selected when recursively calling combineHelper. Line 33 does not select the item and selected is unchanged in the recursive call. Either the item is selected or it is not. The helper function recursively calls itself to determine whether to select the remaining items.

From the examples of permutations and combinations, you can see recursion is a natural way of solving these problems. Recursion is a good approach when the solutions have “branches”. In permutation, each element can be in one of many locations. After setting one element to a particular location, the next element also can be in one of many locations. By putting recursive calls inside a loop, the solution naturally solves permutations. For combinations, each element may be selected or not and there are two branches. One reason that makes recursion a better solution is that the number of iterations changes. For both cases, the call stack keeps the values of the array index. The index indicates which array element to consider next. Without using recursion, programmers have to allocate memory for keeping the values of the index.

## 16.4 Stack Sort

A stack can be used to sort a sequence of numbers, if the sequence satisfies some conditions. A stack can store information based on the “first-in, last-out” rule. The stack sort algorithm is described as follows:

- 1. Create an empty stack.
- 2. Read one number from the sequence, call it x.
- 3. If the stack is empty, push the number x to the stack.
- 4. If the stack is not empty, we call the number at the top of the stack y.
- 5. If y <= x, pop y from the stack. Continue steps 4 and 5 until either the stack is empty or top of the stack is greater than x.
- 6. If y > x, then push x to the stack.
