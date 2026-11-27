
使用栈来跟踪等待分区的范围。我们解决方案的主要思想是定义一个类

```
class Range {
    int start;
    int end;
    public:
    Range(int s, int e) {
        start = s;
        end = e;
    }
};
```

来跟踪数组中仍待分区的范围。因此，我们使用STL栈来定义这些范围的栈：

### stackRangeQuickSort:

然后我们使用一个函数 qsort(int arr[], int size)，它通过最初将从 0 到 size-1 的范围压入栈来对数组 arr 进行排序。然后我们反复从栈中弹出一个范围，对该范围进行分区，并将左右子范围重新压入栈（如果需要）。当栈为空时，算法结束。伪代码如下：

```
qsort(int arr[], int size) {
    stack<Range> s;
    s.push(new Range(0, size-1));
    while (!s.empty()) {
        Range *r = s.top();
        s.pop();
        // partition the range r into two smaller ranges
        // push the two smaller ranges onto the stack
    }
}
```

完整的解决方案（复用了第14章中的 partition 函数）在示例 16-8 中给出。请注意，我们将 qsort 函数声明为 Range 的友元，以允许访问 Range 的私有成员。

注意：语句 `s.push(Range(0, size-1));` 通过调用构造函数创建一个 `Range` 对象。然后将该 `Range` 对象压入栈中。

### 程序 18-9

```
1 // This program illustrates the use of a stack to
2 // implement a nonrecursive quicksort.
3 #include <iostream>
4 #include <cstdlib> // Needed for rand.
5 #include <ctime> // Needed for time.
6 #include <stack> // Needed for stack.
7 using namespace std;
8 
9 // Function prototypes.
10 void quickSort(int [], int, int);
11 int partition(int [], int, int);
12 void display(int [], int, int);
13 
14 // Range is used to indicate a segment
15 // of an array that is still to be sorted.
16 class Range
17 {
18 public:
19 // Make Range a friend.
20 friend void quickSort(int [], int);
21 friend int partition(int [], int, int);
22 friend void display(int [], int, int);
23 
24 private:
25 int start; // Starting subscript.
26 int end; // Ending subscript.
27 };
28 
29 int main()
30 {
31 const int SIZE = 100;
32 int values[SIZE];
33 
34 // Fill the array with
35 // random values in the range 1 through 100.
36 srand(time(0));
37 for (int count = 0; count < SIZE; count++)
38 values[count] = (rand() % 100) + 1;
39 
40 // Display the array.
cout << "the file " << filename << " cannot be "
<< "opened.";
exit(1);
}
// Read the file and count the number of items in the
// file. Take care not to overrun the ARRAY.
size = 0;
while (inputFile >> array[size])
size++;
if (size == MAX)
{
cout << "Too many items in array.\n";
exit(1);
}
// Then the quicksort array.
cout << "The original array is: " << endl;
outputArray(array, size);
// Perform the sort and output the result.
qsort(array, size);
cout << "The sorted array is: " << endl;
outputArray(array, size);
outputArray(array, size);
return 0;
}
///////////////////////////////////////////////////////////////
// qsort performs a nonrecursive quicksort //
// on the array a[] of the given size. //
///////////////////////////////////////////////////////////////
void qsort(int a[], int size)
{
// qsort doesn't sort 1-element slices
// qsort holds segments of the array that have not
// yet been sorted.
stack<Range> qStack;
int pivot, start, end;

qStack.push(Range(0, size-1));
// as long as the stack is not empty, waiting to be sorted,
// process a range in the stack.
// if the range only has one element, it and then
// put the resulting two smaller ranges onto the stack.
while (!qStack.empty())
{
    // get current range
    Range curRange = qStack.top();
    qStack.pop();

    // get the endpoints of the current Range
    int start = curRange.start;
    int end = curRange.end;

    // start = currentRange.start;
    // end = currentRange.end;
    if (start < end)
    {
        pivot = partition(a, start, end);
        // Store the resulting smaller ranges for later
        // processing.
        qStack.push(Range(start, pivot-1));
        qStack.push(Range(pivot + 1, end));
    }
}
```

```
// ************************************************************
// partitions rearrange the entries in the array so that
// the first value in the partition (called the pivot) is
// set to so that all values greater than or equal to the
// pivot are on the right of the pivot and all values less
// than are on the left of the pivot.
// ************************************************************
```

```
int partition(int arr[], int start, int end)
{
    int pivot = arr[start];
    int count = 0;
    // Iterate over the array elements to
    // partition the subarray from start to end.
    for (int i = start + 1; i <= end; i++) {
        if (arr[i] <= pivot)
            count++;
    }
    // Giving pivot element its correct position
    int pivotPosition = start + count;
    swap(arr[pivotPosition], arr[start]);
    // Sort the left and right parts of the
    // pivot element.
    int i = start, j = end;
    while (i < pivotPosition && j > pivotPosition) {
        while (arr[i] <= pivot) {
            i++;
        }
        while (arr[j] > pivot) {
            j--;
        }
        if (i < pivotPosition && j > pivotPosition) {
            swap(arr[i++], arr[j--]);
        }
    }
    return pivotPosition;
}
```

```
// Outputs an array's elements.
void printArray(int arr[], int size)
{
    for (int k = 0; k < size; k++)
        cout << arr[k] << " ";
    cout << endl;
}
int main()
{
    int arr[] = { 45, 32, 14, 55 };
    int n = sizeof(arr) / sizeof(arr[0]);
    int pivotIndex = partition(arr, 0, n - 1);
    cout << "Pivot index: " << pivotIndex << endl;
    printArray(arr, n);
    return 0;
}
```

> 程序输出
> 原始数组为：
> 45 32 14 55
> 排序后的数组为：
> -45 12 34 45 78 90

> **注意：** 友元概念应谨慎使用，因为它通过将成员声明为私有来绕过类对成员提供的保护。请注意，在前面的代码以及 Range 类中的任何其他地方，范围成员均由友元函数 quickSort() 访问。

## 18.8 将所有内容整合在一起：将后缀表达式转换为中缀表达式

栈可用于求值后缀表达式。让我们看看如何实现这一点。我们仅限于只包含数字和二元运算符 +、-、* 和 / 的后缀表达式。

从第14章可知，后缀表达式要么是一个单独的数字，要么是两个后缀表达式后跟一个运算符。对单数字后缀表达式求值很简单：我们只需返回该数字。对于非平凡情况，我们必须按顺序求值两个后缀表达式，并将运算符应用于这两个值。为了保存运算符，我们检索之前保存的两个值并应用运算符。

要了解该方法的工作原理，请考虑示例 2 3 -

数字 2 和 3 是单数字后缀表达式，我们只需保存它们的值以备后用。然后，当我们遇到减号运算符时，我们检索两个保存的值，并将减号运算符应用于它们，从而得到整个表达式的值。一般来说，任何后缀表达式都可以通过从左到右读取表达式来求值，遇到每个操作数时将其入栈。它被压入栈中，以等待稍后由运算符应用。当遇到运算符时，其两个操作数被从栈中弹出，并将运算符应用于它们以产生一个值。这个值随后又被压入栈中，以等待稍后由运算符应用。此时，栈中应该只有一个值。栈上的值就是后缀表达式的值。

这一相同的想法可用于将后缀表达式转换为中缀表达式。同样，我们从左到右读取输入的后缀表达式。不过这次，我们使用字符串栈而不是整数栈。读取的任何数字
