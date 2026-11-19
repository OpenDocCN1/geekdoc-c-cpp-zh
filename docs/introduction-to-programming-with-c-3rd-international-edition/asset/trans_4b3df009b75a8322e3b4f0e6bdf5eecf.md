

```
13 return mid; // base case
14 else // recursive call
15 return binarySearch(list, key, mid + 1, high);
16 }
17 }
18 int binarySearch(const int list[], int key, int size) // binarySearch function
19 {
20 int low = 0;
21 int high = size - 1;
22 return binarySearch(list, key, low, high); // call helper function
23 }
24 }
25 int main()
26 {
27 int list[] = { 2, 4, 7, 10, 11, 45, 50, 59, 60, 66, 69, 70, 79};
28 int i = binarySearch(list, 2, 13); // Returns 0
29 int j = binarySearch(list, 11, 13); // Returns 4
30 int k = binarySearch(list, 12, 13); // Returns -6
31
32 cout << "binarySearch(list, 2, 13) returns " << i << endl;
33 cout << "binarySearch(list, 11, 13) returns " << j << endl;
34 cout << "binarySearch(list, 12, 13) returns " << k << endl;
35
36 return 0;
37 }
```

```
binarySearch(list, 2, 13) returns 0
binarySearch(list, 11, 13) returns 4
binarySearch(list, 12, 13) returns -6
```

第 18 行的 binarySearch 函数在整个列表中查找键。第 4 行的辅助 binarySearch 函数在索引从 low 到 high 的列表中查找键。

第 18 行的 binarySearch 函数将 low = 0 和 high = size - 1 的初始数组传递给辅助 binarySearch 函数。辅助函数被递归调用，以在不断缩小的子数组中查找键。

- 17.10 使用分别在清单 17.3 和 17.4 中定义的函数，显示 isPalindrome("abcba") 的调用栈。
- 17.11 使用清单 17.5 中定义的函数，显示 selectionSort("abcba") 的调用栈。
- 17.12 什么是递归辅助函数？

## 17.6 汉诺塔

经典的汉诺塔问题可以使用递归轻松解决，但否则难以解决。

汉诺塔问题是递归的经典示例。它可以使用递归轻松解决，但否则难以解决。该问题涉及将指定数量的不同大小的磁盘从一座塔移动到另一座塔，同时遵守以下规则：

- 有 n 个磁盘，标记为 1、2、3、..., n，以及三座塔，标记为 A、B 和 C。
- 任何时候，磁盘不能放在比它小的磁盘之上。
- 所有磁盘最初都放在塔 A 上。
- 每次只能移动一个磁盘，且必须是塔顶的磁盘。

目标是在 C 的协助下将所有磁盘从 A 移动到 B。例如，如果你有三个磁盘，将所有磁盘从 A 移动到 B 的步骤如图 17.5 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_663_0.png)

**图 17.5** 汉诺塔问题的目标是将磁盘从塔 A 移动到塔 B，且不违反规则。

**注意** 汉诺塔是计算机科学中的经典问题。许多网站都专门讨论这个问题。网站 www.cut-the-knot.org/recurrence/hanoi.html 值得一看。

在三个磁盘的情况下，你可以手动找到解决方案。然而，对于更多数量的磁盘——即使是四个——问题也相当复杂。幸运的是，该问题具有固有的递归性质，这导致了一个直接的递归解决方案。

该问题的基本情况是 n = 1。如果 n == 1，你可以简单地将磁盘从 A 移动到 B。当 n > 1 时，你可以将原问题分解为三个子问题并按顺序求解。

- 1. 在塔 B 的协助下，递归地将前 n - 1 个磁盘从 A 移动到 C，如图 17.6 中步骤 1 所示。
- 2. 将磁盘 n 从 A 移动到 B，如图 17.6 中步骤 2 所示。
- 3. 在塔 A 的协助下，递归地将 n - 1 个磁盘从 C 移动到 B，如图 17.6 中步骤 3 所示。

![](img/ee1edca5e149dc7b6a059a942086b278_664_0.png)

图 17.6 汉诺塔问题可以分解为三个子问题。

以下函数在 auxTower 的协助下，将 n 个磁盘从 fromTower 移动到 toTower：

```
void moveDisks(int n, char fromTower, char toTower, char auxTower)
```

该函数的算法可以描述如下：

```
if (n == 1) // Stopping condition
  Move disk 1 from the fromTower to the toTower;
else
{
  moveDisks(n - 1, fromTower, auxTower, toTower);
  Move disk n from the fromTower to the toTower;
  moveDisks(n - 1, auxTower, toTower, fromTower);
}
```

清单 17.7 提示用户输入磁盘数量，并调用递归函数 moveDisks 以显示移动磁盘的解决方案。

## 清单 17.7 TowersOfHanoi.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 // The function for finding the solution to move n disks
5 // from fromTower to toTower with auxTower
6
7 void moveDisks(int n, char fromTower,
8 char toTower, char auxTower)
9 {
10     if (n == 1) // Stopping condition
11     cout << "Move disk " << n << " from " <<
12     fromTower << " to " << toTower << endl;
13     else
14     {
15     moveDisks(n - 1, fromTower, auxTower, toTower);
16     cout << "Move disk " << n << " from " <<
17     fromTower << " to " << toTower << endl;
18     moveDisks(n - 1, auxTower, toTower, fromTower);
19     }
20 }
21
22 int main()
23 {
24     // Read number of disks, n
25     cout << "Enter number of disks: ";
26     int n;
27     cin >> n;
28
29     // Find the solution recursively
30     cout << "The moves are: " << endl;
31     moveDisks(n, 'A', 'B', 'C');
32
33     return 0;
34 }
```

输入磁盘数量：4
移动步骤如下：
将磁盘 1 从 A 移动到 C
将磁盘 2 从 A 移动到 B
将磁盘 1 从 C 移动到 B
将磁盘 3 从 A 移动到 C
将磁盘 1 从 B 移动到 A
将磁盘 2 从 B 移动到 C
将磁盘 1 从 A 移动到 C
将磁盘 4 从 A 移动到 B
将磁盘 1 从 C 移动到 B
将磁盘 2 从 C 移动到 A
将磁盘 1 从 B 移动到 A
将磁盘 3 从 C 移动到 B
将磁盘 1 从 A 移动到 C
将磁盘 2 从 A 移动到 B
将磁盘 1 从 C 移动到 B

这个问题本质上是递归的。使用递归可以找到自然、简单的解决方案。如果不使用递归，解决这个问题将会很困难。

考虑跟踪 n = 3 时的程序。连续的递归调用如图 17.7 所示。如你所见，编写程序比跟踪递归调用更容易。系统在幕后使用栈来跟踪调用。在某种程度上，递归提供了一种抽象级别，向用户隐藏了迭代和其他细节。

![](img/ee1edca5e149dc7b6a059a942086b278_666_0.png)

图 17.7 调用 moveDisks(3, 'A', 'B', 'C') 会递归地生成对 moveDisks 的调用。

检查点 17.13 对于 moveDisks(3, 'A', 'B', 'C')，清单 17.7 中的 moveDisks 函数被调用多少次？

## 17.7 八皇后

八皇后问题可以使用递归求解。

本节给出了前面介绍的八皇后问题的递归解法。任务是在棋盘的每一行放置一个皇后，使得任何两个皇后都不能互相攻击。你可以使用二维数组来表示棋盘。但是，由于每行只能有一个皇后，使用一维数组表示每行中皇后的位置就足够了。因此，让我们按如下方式声明数组 queens：

```
int queens[8];
```

将 j 赋值给 queens[i] 表示在行 i 和列 j 放置一个皇后。图 17.8a 显示了图 17.8b 中棋盘对应的数组 queens 的内容。

| queens[0] | 0 |
| queens[1] | 6 |
| queens[2] | 4 |
| queens[3] | 7 |
| queens[4] | 1 |
| queens[5] | 3 |
| queens[6] | 5 |
| queens[7] | 2 |

![](img/ee1edca5e149dc7b6a059a942086b278_666_1.png)

图 17.8 queens[i] 表示行 i 中皇后的位置。

清单 17.8 是一个用于求解八皇后问题的程序。

## 清单 17.8 EightQueen.cpp

```
1 #include <iostream>
2 using namespace std;
3
4 const int NUMBER_OF_QUEENS = 8; // Constant: eight queens
5 int queens[NUMBER_OF_QUEENS];
6
7 // Check whether a queen can be placed at row i and column j
8 bool isValid(int row, int col)
9 {
10 for (int i = 1; i <= row; i++)
11 if (queens[row - i] == col // Check column
12 || queens[row - i] == col - i // Check upper left diagonal
13 || queens[row - i] == col + i) // Check upper right diagonal
14 return false; // There is a conflict
15
16 return true; // No conflict
17 }
18
19 // Display the chessboard with eight queens
20 void printResult()
21 {
22 cout << "\n\n";
23 for (int row = 0; row < NUMBER_OF_QUEENS; row++)
24 {
25 for (int column = 0; column < NUMBER_OF_QUEENS; column++)
26 cout << (column == queens[row] ? "| Q" : "| ");
27 cout << "\n";
28 }
29 }
30
31 // Search to place a queen at the specified row
32 bool search(int row)
33 {
34 if (row == NUMBER_OF_QUEENS) // Stopping condition
35 return true; // A solution found to place 8 queens in 8 rows
36
37 for (int column = 0; column < NUMBER_OF_QUEENS; column++)
38 {
39 queens[row] = column; // Place a queen at (row, column)
40 if (isValid(row, column) && search(row + 1))
41 return true; // Found, thus return true to exit for loop
42 }
43
44 // No solution for a queen placed at any column of this row
45 return false; // not found
46 }
47
48 int main()
49 {
50 search(0); // Start search from row 0. Note row indices are 0 to 7
51 printResult(); // Display result
52
53 return 0;
54 }
```

| | Q | | | | | | |
|---|---|---|---|---|---|---|---|
| | | | | Q | | | |
| | | | | | | | Q |

![](img/ee1edca5e149dc7b6a059a942086b278_667_0.png)

