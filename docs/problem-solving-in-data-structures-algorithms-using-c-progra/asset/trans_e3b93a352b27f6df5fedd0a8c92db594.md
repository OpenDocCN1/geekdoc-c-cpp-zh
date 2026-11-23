

```
8. }
```

### 分析

第 1 行：基数值也随数字一起提供。

第 4 行：计算数字的余数并将其存储在 digit 中。

第 5-6 行：如果数字大于基数，则将数字除以基数的结果作为参数递归传递给 printInt() 函数。

第 7 行：数字将按高位优先，然后是低位数字的顺序打印。

时间复杂度为 O(N)

## 整数转字符串

### 程序 1.23

```
1. char * intToStr(char *p, unsigned int number)
2. {
3. char digit = number % 10 + '0';
4. if (number /= 10)
5. p = intToStr(p, number);
6. *p++ = digit;
7. return (p);
8. }
```

### 分析

第 1 行：字符缓冲区 p 作为参数传递，number 也作为参数传递，需要将其转换为字符串。

第 3 行：将数字的最低有效位转换为对应的字符

第 4-5 行：如果数字大于 10，则将数字除以 10 的结果作为参数递归传递给 intToStr() 函数。

第 6 行：字符按高位优先，然后是低位数字的顺序存储在缓冲区 p 中。

时间复杂度为 O(N)

## 汉诺塔

汉诺塔（又称梵天塔）。给定三根柱子和 N 个磁盘，最初所有磁盘按递减大小顺序放在第一根柱子（最左侧）上。目标是将整个磁盘堆栈从第一座塔移到第三座塔（最右侧），每次只能移动一个磁盘，且不能将较大的磁盘放在较小的磁盘上。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_54_0.png)

### 程序 1.24

```
void towerOfHanoi(int num, char src, char dst, char temp)
{
    if (num < 1)
        return;
    towerOfHanoi(num - 1, src, temp, dst);
    printf("\n Move disk %d from peg %c to peg %c", num, src, dst);
    towerOfHanoi(num - 1, temp, dst, src);
}

int main()
{
    int num = 4;
    printf("The sequence of moves involved in the Tower of Hanoi are :\n");
    towerOfHanoi(num, 'A', 'C', 'B');
    return 0;
}
```

分析：汉诺塔问题：若要将 N 个磁盘从源柱移动到目标柱，则先将 N-1 个磁盘从源柱移动到临时柱，再将第 N 个（最底部的）磁盘从源柱移动到目标柱，最后将 N-1 个磁盘从临时柱移动到目标柱。

## 最大公约数 (GCD)

### 程序 1.25

```
1. int GCD(int m, int n)
2. {
3.     if(m<n)
4.     return (GCD(n, m));
5.     if(m%n == 0)
6.     return (n);
7.     return(GCD(n, m%n));
8. }
```

分析：使用欧几里得算法求最大公约数。GCD(n, m) == GCD(m, n mod m)

## 斐波那契数

### 程序 1.26

```
1. int fibonacci(int n)
2. {
3.     if (n <= 1)
4.     return n;
5.     return fibonacci(n - 1) + fibonacci(n - 2);
6. }
```

分析：斐波那契数是通过将前两个数相加来计算的。

该解决方案存在效率问题，我们将在后续章节中介绍更好的解决方案。

### 程序 1.27

```
1. void printArray(int arr[], int count)
2. {
3.     printf("Values stored in array are : ");
4.     for (int i = 0; i < count; i++)
5.     {
6.         printf(" %d ", arr[i]);
7.     }
8.     printf("\n");
9. }
10. void swap(int *arr, int x, int y) {
11.     int temp = arr[x];
12.     arr[x] = arr[y];
13.     arr[y] = temp;
14.     return;
15. }
16. void permutation(int *arr, int i, int length) {
17.     if (length == i) {
18.         printArray(arr, length);
19.         return;
20.     }
21.     int j = i;
22.     for (j = i; j < length; j++) {
23.         swap(arr, i, j);
24.         permutation(arr, i + 1, length);
25.         swap(arr, i, j);
26.     }
27.     return;
28. }
29. int main()
30. {
31.     int arr[5];
32.     for (int i = 0; i < 5; i++)
33.     {
34.         arr[i] = i;
35.     }
36.     permutation(arr, 0, 5);
37. }
```

分析：在排列函数中，每次递归调用时，索引“i”处的数字会与它右侧的所有数字逐一交换。由于该数字会与右侧所有数字逐一交换，因此会产生所有可能的排列。

## 递归二分查找

### 程序 1.28

```
1. /* Binary Search Algorithm – Recursive Way */
2. int BinarySearchRecursive(int arr[], int low, int high, int value)
3. {
4.     if(low > high)
5.     return -1;
6.     int mid = low + (high-low)/2; /* To avoid the overflow */
7.     if (arr[mid] == value)
8.     return mid;
9.     else if (arr[mid] < value)
10.    return BinarySearchRecursive(arr, mid + 1, high, value);
11.    else
12.    return BinarySearchRecursive(arr, low, mid - 1, value);
13. }
```

分析：我们之前已经见过类似的迭代解法。现在让我们看看同一问题的递归解法，在这个解法中，我们也将搜索空间对半划分，并执行与迭代解法中相同的操作。

## 练习

- 1. 求数组中所有元素的平均值。

- 2. 求二维数组中所有元素的和。

- 3. 找出数组中最大的元素。

- 4. 找出数组中最小的元素。

- 5. 找出数组中第二大的数字。

- 6. 打印数组中所有的极大值。（如果某个索引处之前和之后的值都比它小，或者不存在，则该值为极大值。）

  - 提示：
  - a) 从数组末尾开始遍历，并跟踪最大元素。
  - b) 如果遇到大于 max 的元素，则打印该元素并更新 max。

- 7. 打印数组中的交替元素。

- 8. 给定一个包含 0 或 1 的数组，编写程序将 0 放在左侧，1 放在右侧。

- 9. 给定一组区间，合并所有重叠的区间。

  - 输入：{[1, 4], [3, 6], [8, 10]}
  - 输出：{[1, 6], [8, 10]}

- 10. 编写一个函数，以区间作为输入并处理重叠区间。

- 11. 原地反转数组。（不能使用任何额外数组，否则空间复杂度应为 O(1）。）

  - 提示：使用两个变量 start 和 end。start 设置为 0，end 设置为 (n-1)。
  - 递增 start 并递减 end。交换 arr[start] 和 arr[end] 处存储的值。当 start 等于 end 或 start 大于 end 时停止。

- 12. 给定一个由 0 和 1 组成的数组。我们需要对其排序，使所有 0 都在所有 1 之前。

  - 提示：使用两个变量 start 和 end。start 设置为 0，end 设置为 (n-1)。递增 start 并递减 end。仅当 arr[start] == 1 且 arr[end] == 0 时，交换 arr[start] 和 arr[end] 处存储的值。当 start 等于 end 或 start 大于 end 时停止。

- 13. 给定一个由 0、1 和 2 组成的数组。我们需要对其排序，使所有 0 都在所有 1 之前，所有 1 都在所有 2 之前。

  - 提示：与上述相同，首先将 0 和 1 视为一组，将所有 2 移到右侧。然后再次遍历数组对 0 和 1 进行排序。

- 14. 在大小为 n 的数组中查找重复元素，其中每个元素的取值范围为 0 到 n-1。

  - 提示：
  - 方法 1：将每个元素与数组中的所有元素进行比较（使用两个循环）O(n^2) 解法
  - 方法 2：维护一个哈希表。如果第一次遇到某个元素，则将其哈希值设置为 1。当再次看到相同的值时，可以看到哈希值已经是 1，因此可以打印该值。O(n) 解法，但需要额外空间。
  - 方法 3：我们将利用约束条件“每个元素的取值范围为 0 到 n-1”。我们可以取一个大小为 n 的数组 arr[] 并将所有元素设置为 0。每当得到一个值（假设为 val）时，我们将 arr[val] 索引处的值加 1。最后，我们可以遍历数组 arr 并打印重复的值。额外空间复杂度为 O(n)，将小于哈希表方法。

- 15. 在已排序并旋转的数组中查找最大元素。

  - 复杂度：O(logn)
  - 提示：使用二分查找算法。

- 16. 给定一个包含 'n' 个元素和一个值 'x' 的数组，找出数组中和为 'x' 的两个元素。

  - 提示：
  - 方法 1：对数组进行排序。
  - 方法 2：使用哈希表。

