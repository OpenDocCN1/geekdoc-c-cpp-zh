

- 7. 重复步骤 2 到 6，直到完成输入序列。
- 8. 如果栈不为空，则将栈中所有剩余数字弹出。
- 9. 若输入序列是可栈排序的（定义见下文），则从栈中弹出的数字序列是有序的。栈排序是一个在理论上很有趣的算法，因为它速度快（比快速排序更快），但仅在特定条件下有效。

考虑第一个示例：序列 < 2, 1 >。从序列中读取 2 时，栈为空，将 2 压入栈（步骤 3）。接下来，从序列中读取 1，1 小于栈顶元素，因此将 1 压入栈（步骤 6）。现在序列已结束，我们从栈中弹出数字（步骤 8），结果为 < 1, 2 >。表 16.3 (a) 展示了步骤。

| 输入 | 2, 1 | 1, 2 | 1, 3, 2 | 2, 3, 1 |
|---|---|---|---|---|
| 栈 | 2<br>1 | 1 2<br>1 2 | 1 3 2<br>3 | 2 3<br>1 |
| 输出 | -<br>2<br>1 2 | -<br>1<br>1, 2 | -<br>1<br>3<br>1, 2, 3 | -<br>2<br>2<br>2, 1, 3 |

(a) (b) (c) (d)

下一个示例考虑序列 < 1, 2 >。表 16.3 (b) 展示了步骤。从序列中读取第一个数字 1 并将其压入栈。读取第二个数字 2。因为 1 小于 2，所以将 1 从栈中弹出并发送到输出（步骤 5）；将 2 压入栈（步骤 3）。没有更多数字可用。弹出唯一的数字 2，结果为 < 1, 2 >。

表 16.3 (c) 展示了第三个示例；输入是序列 < 1, 3, 2 >。从序列中读取第一个数字 1 并将其压入栈。读取第二个数字 3。因为 1 小于 3，所以将 1 从栈中弹出并发送到输出；将 3 压入栈。第三个数字小于 3，将 2 压入栈。弹出数字，结果为 < 1, 2, 3 >。

在第四个示例中，输入序列是 < 2, 3, 1 >。读取第一个数字 2 并将其压入栈。第二个数字 3 更大；将 2 从栈中弹出并发送到输出。将数字 3 压入栈。最后一个数字是 1 并将其压入栈。由于没有更多数字，弹出栈，输出序列为 < 2, 1, 3 >。数字 *未* 排序。此过程失败。栈排序可以对一些数字序列进行排序，但无法对其他序列进行排序。

是否有方法判断一个数字序列是否是“可栈排序”的？设 M 为整个序列中的最大值。不失一般性，一个数字序列可以分为三部分：M 之前的 A、M 本身以及 M 之后的 B。第一部分或第三部分（或两者）可能为空。如果 M 是序列的第一个元素，则 A 为空。如果 M 是序列的最后一个元素，则 B 为空。如果整个序列只有一个元素，则它必为 M，A 和 B 均为空。如果最大值 M 出现多次，则选择第一个。换言之，M 不得出现在 A 中，且 A 中的数字必须小于 M。M 出现在 B 中（一次或多次）是可以接受的。

A：M 之前   M B：M 之后

算法的步骤 5 在读取 M 时会弹出栈中的所有数字。设 M_A 为 A 中的最大值。当然，M_A < M，因为 M 是整个序列的最大值。设 m_B 为 B 中的最小值。当 M 压入栈时，A 中的每个数字都必须已经被弹出。如果 m_B < M_A，在正确的输出中

| 栈 | 1 | 5 | 2 | 3 | 5 | 4 | |
|---|---|---|---|---|---|---|---|
| | | 5 | 5 | 3 | 5 | 4 | |
| | | | 2 | 5 | 5 | 5 | |
| 输出 | - | < 1 > | < 1 > | < 1, 2 > | < 1, 2, 3 > | < 1, 2, 3 > | < 1, 2, 3, 4, 5, 5 > |

m_B 应在 M_A 被弹出之前弹出。然而，当 M 压入栈时，M_A 已经被弹出，m_B 没有机会在 M_A 被弹出之前弹出。因此，栈排序对该序列失败。在最后一个示例 < 2, 3, 1 > 中，M 是 3，M_A 是 2，m_B 是 1。条件 m_B < M_A 满足，因此 < 2, 3, 1 > 不是可栈排序的。

序列 < 1, 5, 2, 3, 5, 4 > 是可栈排序的吗？注意，最大值 5 在这个序列中出现了两次。表 16.4 展示了步骤。按照前面描述的过程，第一个数字 1 被压入栈。

下一个数字大于 1，因此弹出 1 并压入 5。输出为 < 1 >。第三个数字 2 小于 5 并被压入。下一个数字是 3，因此从栈中弹出 2 并压入 3。输出为 < 1, 2 >。下一个数字是 5，因此弹出 3 并压入 5。输出为 < 1, 2 >。最后一个数字 4 被压入。最后，弹出所有数字，输出序列为 < 1, 2, 3, 4, 5, 5 >。它是有序的。因此，< 1, 5, 2, 3, 5, 4 > 是可栈排序的。

如果相同的最大值 M（本例中为 5）出现多次，应选择哪个 M 来将序列分为 A、M 和 B？应该是第一个 M、第二个 M、最后一个 M，还是任选一个？答案是第一个 M，因为我们只比较 B 中的最小元素，而不关心 B 中的最大元素。如果选择非第一个 M，则第一个 M 位于 A 中，且 M_A 必为 M。如果 B 包含除 M 以外的任何数字，则 m_B 必小于 M。我们会认为该序列不可栈排序；然而，前一个示例是可栈排序的。

将序列分为三部分后，对 A 和 B 递归应用相同的过程，以确定它们是否可栈排序。检查是否可栈排序的算法描述如下：

- 1. 空序列是可栈排序的。这是一个基础用例。
- 2. 查找序列中的最大值。如果该值在数组中出现多次，则选择第一个。
- 3. 将序列分为三部分。
- 4. 如果 A 和 B 均为空，则该序列是可栈排序的。该序列只有一个元素，即 M。这是另一个基础用例。
- 5. 如果 A 为空（B 必不为空），则跳转到步骤 9。
- 6. 如果 B 为空（A 必不为空），则跳转到步骤 8。
- 7. 由于 A 和 B 均不为空，查找 M_A 和 m_B。如果 M_A > m_B，则该序列不可栈排序。这是另一个基础用例。
- 8. 递归检查 A 是否可栈排序。
- 9. 递归检查 B 是否可栈排序。

以下实现检查序列是否可栈排序。

```c
// CH16:stacksort.c
int findIndex(int * arr, int first, int last, int maxmin)
// find the index of the largest or smallest element
// the range is expressed by the indexes [first, last]
// maxmin = 1: find largest, maxmin = 0: find smallest
{
int ind;
int answer = first;
for (ind = first + 1; ind <= last; ind ++)
{
if (((maxmin == 1) && (arr[answer] < arr[ind])) ||
((maxmin == 0) && (arr[answer] > arr[ind])))
{ answer = ind; }
}
return answer;
}
int findMaxIndex(int * arr, int first, int last)
{
return findIndex(arr, first, last, 1);
}
int findMinIndex(int * arr, int first, int last)
{
return findIndex(arr, first, last, 0);
}
int isStackSortable(int * arr, int first, int last)
// check whether the range of the array is sortable
// return 1 if the range of the array is sortable
// return 0 if the range of the array is not sortable
{
if (first >= last) // no or one element is stack sortable
{ return 1; }
int maxIndex = findMaxIndex(arr, first, last);
// consider the four cases:
// 1. both A and B are empty
// Only one element, it is stack sortable already checked earlier
// 2. A is empty, B is not empty
// check whether B is stack sortable
if (first == maxIndex)
{ return isStackSortable(arr, first + 1, last); }
// 3. A is not empty, B is empty
// check whether A is stack sortable
if (maxIndex == last)
{ return isStackSortable(arr, first, last - 1); }
// 4. neither is empty
int maxAIndex = findMaxIndex(arr, first, maxIndex - 1);
int minBIndex = findMinIndex(arr, maxIndex + 1, last);
if (arr[maxAIndex] > arr[minBIndex]) // not stack sortable
{ return 0; }
int sortA = isStackSortable(arr, first, maxIndex - 1);
int sortB = isStackSortable(arr, maxIndex + 1, last);
return (sortA && sortB); // return 1 only if both are 1
}
```

对于包含 n 个互不相同数字的数组，共有 n! 个排列。其中，\(\frac{1}{n+1} C_{2n}^n\) 个是可栈排序的。这称为 *卡特兰数*。证明将在第 265 页给出。

