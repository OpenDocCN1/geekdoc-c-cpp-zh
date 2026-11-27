

列表中的其他值。我们的这个函数版本选择列表中间的元素作为基准值，然后扫描列表的其余部分，查找小于基准值的值。

partition 函数的代码如下所示：

```
int partition(int set[], int start, int end)
{
   int pivotValue, pivotIndex, mid;

   mid = (start + end) / 2;
   swap(set[start], set[mid]);
   pivotIndex = start;
   pivotValue = set[start];
   for (int scan = start + 1; scan <= end; scan++)
   {
      if (set[scan] < pivotValue)
      {
         pivotIndex++;
         swap(set[pivotIndex], set[scan]);
      }
   }
   swap(set[start], set[pivotIndex]);
   return pivotIndex;
}
```

> 注意：partition 函数最初并不会将值排序到最终顺序。它的任务只是将小于基准值的值移动到基准值的左侧，将大于基准值的值移动到基准值的右侧。只要满足该条件，它们可以以任何顺序出现。整个列表的最终排序顺序是通过对 quickSort 的递归调用累积实现的。

对列表进行分区有多种不同的方法。如前所述，上面函数中所示的方法选择中间值作为基准值。然后将该值移动到列表的开头（通过与那里存储的值交换）。这简化了下一步，即扫描列表。

一个 for 循环扫描列表的其余部分，当找到值小于基准值的元素时，将该值移动到基准点左侧的位置。

第三个函数 swap 用于交换列表中任意两个元素的值。该函数如下所示。

```
void swap(int &value1, int &value2)
{
   int temp = value1;
   value1 = value2;
   value2 = temp;
}
```

程序 19-11 演示了此处所示的 QuickSort 算法。

## Program 19-11

```
// This program demonstrates the QuickSort Algorithm.
#include <iostream>
using namespace std;

// Function prototypes
void quickSort(int [], int, int);
int partition(int [], int, int);
void swap(int &, int &);

int main()
{
   const int SIZE = 10; // Array size
   int count;
   int array[SIZE] = {7, 3, 9, 2, 0, 1, 8, 4, 6, 5};

   // Display the array contents.
   for (count = 0; count < SIZE; count++)
      cout << array[count] << " ";
   cout << endl;

   // Sort the array.
   quickSort(array, 0, SIZE - 1);

   // Display the array contents.
   for (count = 0; count < SIZE; count++)
      cout << array[count] << " ";
   cout << endl;
   return 0;
}

//******************************************************************
// quickSort uses the quicksort algorithm to *
// sort set, from set[start] through set[end]. *
//******************************************************************

void quickSort(int set[], int start, int end)
{
   int pivotPoint;

   if (start < end)
   {
      // Get the pivot point.
      pivotPoint = partition(set, start, end);
      // Sort the first sublist.
      quickSort(set, start, pivotPoint - 1);
46     // Sort the second sublist.
47     quickSort(set, pivotPoint + 1, end);
48   }
49 }
50 //******************************************************************
51 //* partition selects the value in the middle of the                   *
52 //* array set as the pivot. The list is rearranged so                  *
53 //* all the values less than the pivot are on its left                 *
54 //* and all the values greater than pivot are on its right.           *
55 //******************************************************************
56
57 int partition(int set[], int start, int end)
58 {
59   int pivotValue, pivotIndex, mid;
60
61   mid = (start + end) / 2;
62   swap(set[start], set[mid]);
63   pivotIndex = start;
64   pivotValue = set[start];
65   for (int scan = start + 1; scan <= end; scan++)
66   {
67     if (set[scan] < pivotValue)
68     {
69       pivotIndex++;
70       swap(set[pivotIndex], set[scan]);
71     }
72   }
73   swap(set[start], set[pivotIndex]);
74   return pivotIndex;
75 }
76
77 //******************************************************************
78 //* swap simply exchanges the contents of                             *
79 //* value1 and value2.                                                *
80 //******************************************************************
81
82 void swap(int &value1, int &value2)
83 {
84   int temp = value1;
85
86   value1 = value2;
87   value2 = temp;
88 }
```

## Program Output

```
7 3 9 2 0 1 8 4 6 5
0 1 2 3 4 5 6 7 8 9
```

## 19.9 穷举算法

**概念：** 穷举算法是通过查看所有可能的组合来找到最佳项目组合的算法。

如果你需要检查许多可能的组合并找出最佳组合，递归非常有用。例如，考虑使用我们的硬币系统为 $1.00 找零的所有不同方式：

- 1 枚 1 美元硬币，或
- 2 枚 50 美分硬币，或
- 4 枚 25 美分硬币，或
- 1 枚 50 美分硬币和 2 枚 25 美分硬币，或
- 3 枚 25 美分硬币、2 枚 10 美分硬币和 1 枚 5 美分硬币，或
- ... 还有更多可能性。

虽然为 $1.00 找零有很多种方式，但有些方式比其他方式更好。例如，你可能更愿意给一枚 1 美元硬币，而不是 100 枚 1 美分硬币。

一种为了找到最佳项目组合而查看所有可能项目组合的算法称为穷举算法。程序 19-12 提供了一个递归函数，该函数穷举尝试所有可能的硬币组合。然后，该程序显示可用于进行指定找零的组合总数以及最佳硬币组合。

```
Program 19-12

1 // This program demonstrates a recursive function that exhaustively
2 // searches through all possible combinations of coin values to find
3 // the best way to make change for a specified amount.
4 #include <iostream>
5 using namespace std;
6
7
8 // Constants
9 const int MAX_COINS_CHANGE = 100; // Max number of coins to give in change
10 const int MAX_COIN_VALUES = 6; // Max number of coin values
11 const int NO_SOLUTION = INT_MAX; // Indicates no solution
12
13 // Function prototype
14 void makeChange(int, int, int[], int);
15
16 // coinValues - global array of coin values to choose from
17 int coinValues[MAX_COIN_VALUES] = {100, 50, 25, 10, 5, 1 };
18
19 // bestCoins - global array of best coins to make change with
20 int bestCoins[MAX_COINS_CHANGE];
21 // Global variables
22 int numBestCoins = NO_SOLUTION, // Number of coins in bestCoins
23 numSolutions = 0, // Number of ways to make change
24 numCoins; // Number of allowable coins
25
26 int main()
27 {
28 int coinsUsed[MAX_COINS_CHANGE], // List of coins used
29 numCoinsUsed = 0, // The number of coins used
30 amount; // The amount to make change for
31
32 // Display the possible coin values.
33 cout << "Here are the valid coin values, in cents: ";
34 for (int index = 0; index < 5; index++)
35 cout << coinValues[index] << " ";
36 cout << endl;
37
38 // Get input from the user.
39 cout << "Enter the amount of cents (as an integer) "
40 << "to make change for: ";
41 cin >> amount;
42 cout << "What is the maximum number of coins to give as change? ";
43 cin >> numCoins;
44
45 // Call the recursive function.
46 makeChange(numCoins, amount, coinsUsed, numCoinsUsed);
47
48 // Display the results.
49 cout << "Number of possible combinations: " << numSolutions << endl;
50 cout << "Best combination of coins:\n";
51 if (numBestCoins == NO_SOLUTION)
52 cout << "\tNo solution\n";
53 else
54 {
55 for (int count = 0; count < numBestCoins; count++)
56 cout << bestCoins[count] << " ";
57 }
58 cout << endl;
59
60 return 0;
61 }
62
63 /**********************************************************************
64 * Function makeChange. This function uses the following parameters: *
65 * coinsLeft - The number of coins left to choose from. *
66 * amount - The amount to make change for. *
67 * coinsUsed - An array that contains the coin values used so far. *
68 * numCoinsUsed - The number of values in the coinsUsed array. *
69 * *
70 * This recursive function finds all the possible ways to make change *
71 * for the value in amount. The best combination of coins is stored in *
72 * the array bestCoins. *
73 /**********************************************************************
```

