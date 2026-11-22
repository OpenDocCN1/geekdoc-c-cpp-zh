

和语句

```c
printf("Capital letters in JoJo are %s\n",
   find_caps(caps, "JoJo"));
```

将执行五次对 find_caps 的调用，如图 9.16 所示。每个函数调用返回的字符串显示在来自 return 语句的箭头左侧。

### 图 9.16 递归函数 find_caps 调用跟踪

![](img/944e01ebbdc28f505e9d5f582696b394_564_0.png)

### 图 9.17 来自 printf 语句的 find_caps 调用跟踪的事件序列

```
Call find_caps with input argument "JoJo" to determine value to print.
Since 'J' is a capital letter,
prepare to use printf to build a string with 'J'
and the result of calling find_caps with input argument "oJo".
Since 'o' is not a capital letter,
call find_caps with input argument "Jo".
Since 'J' is a capital letter,
prepare to use printf to build a string with 'J'
and the result of calling find_caps with input argument "o".
Since 'o' is not a capital letter,
call find_caps with input argument "".
Return "" from fifth call.
Return "" from fourth call.
Complete execution of printf combining 'J' and "".
Return "J" from third call.
Return "J" from second call.
Complete execution of printf combining 'J' and "J".
Return "JJ" from original call.
Complete call to printf to print Capital letters in JoJo are JJ.
```

图 9.17 显示了先遵循图 9.16 中的彩色箭头，再遵循黑色箭头所产生的事件序列。对函数 find_caps 有五次调用，每次调用的输入参数都不同。所需的大写字母字符串是一个字符一个字符构建的，当函数返回导致递归展开时完成。

## 案例研究 递归选择排序

### 问题

使用选择排序将数组按升序排序。

### 图 9.18 选择排序跟踪

![](img/944e01ebbdc28f505e9d5f582696b394_566_0.png)

### 分析

要对具有 n 个元素（下标 0 .. n - 1）的数组进行选择排序，我们定位数组中的最大元素，然后将最大元素与下标 n - 1 处的元素交换，从而将最大元素放在数组的最终位置。然后，我们定位子数组中剩余的最大元素（下标 0 .. n - 2），并将其与下标 n - 2 处的元素交换，从而将第二大的元素放在倒数第二个位置 n - 2。我们继续此过程，直到整个数组排序完成。

图 9.18 跟踪了此版本选择排序算法的操作。左侧的图显示原始数组。每个后续图显示将下一个最大元素移动到数组最终位置后的数组。较深颜色的子数组表示每次交换后已排序的数组部分。请注意，对具有 n 个元素的数组进行排序最多需要 n - 1 次交换。

### 设计

由于选择排序可以被视为先放置一个元素，然后对子数组进行排序的排序方式，因此它是递归解决方案的良好候选。

### 选择排序的递归算法

- 1. 如果 n 为 1
- 2. 数组已排序。
- 否则
- 3. 将最大数组值放在最后一个数组元素中。
- 4. 排除最后一个数组元素的子数组进行排序
-   (array[0] .. array[n-2])。

### 实现

图 9.19 显示了我们递归算法的一个实现，该实现使用函数 place_largest 执行步骤 3，并使用递归函数 select_sort 执行整个过程。递归函数比原始迭代版本稍微容易理解，因为它包含单个 if 语句而不是循环。但是，递归函数通常执行速度较慢，因为递归函数调用带来了额外的开销。

### 图 9.19 递归选择排序

```
1. /*
2.  * Finds the largest value in list array[0]..array[n-1] and exchanges it
3.  * with the value at array[n-1]
4.  *
5.  * Pre: n > 0 and first n elements of array are defined
6.  * Post: array[n-1] contains largest value
7.  */
8. void
9. place_largest(int array[],
10.            int n)        /* input - number of array elements to
11.                          consider                    */
12. {
13.    int temp,             /* temporary variable for exchange   */
14.        j,                  /* array subscript and loop control  */
15.        max_index;          /* index of largest so far           */
16.    /* Save subscript of largest array value in max_index */
17.    max_index = n - 1;      /* assume last value is largest      */
18.    for (j = n - 2; j >= 0; --j)
19.        if (array[j] > array[max_index])
20.            max_index = j;
21.
22.    /* Unless largest value is already in last element, exchange
23.       largest and last elements                             */
24.    if (max_index != n - 1) {
25.        temp = array[n - 1];
26.        array[n - 1] = array[max_index];
27.        array[max_index] = temp;
28.    }
29. }
```

### 图 9.19（续）

```
30. /*
31. * Sorts n elements of an array of integers
32. * Pre: n > 0 and first n elements of array are defined
33. * Post: array elements are in ascending order
34. */
35. void
36. select_sort(int array[], /* input/output - array to sort */
37. int n) /* input - number of array elements to sort */
38. {
39. if (n > 1) {
40. place_largest(array, n);
41. select_sort(array, n - 1);
42. }
43. }
```

请注意，`select_sort` 函数的逻辑并不完全匹配我们的原始算法或通用递归算法。如果您回顾初始算法，您会发现，如果处于最简单的情况（一个元素的数组），则不需要任何操作。我们没有显式地对简单情况进行测试并留出空的 true 分支，而是选择否定对最简单情况的测试，以便所有操作都在决策的 true 分支上。请注意，如果 `n == 1`，选择排序函数在不执行任何操作的情况下返回。此行为是正确的，因为一个元素的数组始终是排序好的。

## 第 9.4 节练习

### 自查

- 1. 使用激活帧，手动跟踪字符串 “DoD” 上 `find_caps` 函数的执行。
- 2. 跟踪递归 `select_sort` 函数在具有连续元素中存储整数 2、12、15、1 的数组上的执行。

### 编程

- 1. 修改 `find_caps` 函数以创建 `find_digits` 函数，该函数返回由源字符串中所有数字字符组成的字符串。

## 9.5 使用递归进行问题求解

由于 C 没有内置的集合数据结构表示，我们希望使用字符串作为集合来开发一组集合操作的实现。

## 案例研究 集合操作

### 问题

开发一组函数，以对字符集执行 ∈（是元素）、⊆（是子集）和 ∪（并集）操作。此外，开发函数以检查某个集合是否有效（即，它不包含重复字符），检查空集，并以标准集合表示法打印集合。

### 分析

字符串为字符集提供了相当自然的表示。与集合一样，字符串可以具有不同的大小，也可以为空。如果用于保存集合的字符数组被声明为比通用集合中的字符数多一个（以留出空字符的空间），那么集合操作绝不应该产生会溢出数组的字符串。

### 设计

此问题自然地分解为若干子问题，每个子问题对应一个函数。由于这些函数都是基本的集合实用程序，它们各自的算法都非常直接。我们将首先为最简单的函数开发伪代码，并在更复杂的解决方案中引用这些函数。由于本案例研究的一个目标是演示递归的使用，我们暂时将忽略循环结构的存在。

### is_empty(set) 算法

- 1. 初始字符是否为 '\0'？

### is_element(ele, set) 算法

```
1. if is_empty(set)                    /* simple case 1 */
       2. Answer is false.
       else if initial character of set matches ele  /* simple case 2 */
       3. Answer is true.
       else
       4. Answer depends on whether ele
          is in the rest of set.         /* recursive step */
```

