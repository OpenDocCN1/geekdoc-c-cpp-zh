
这与前面的示例完全一样。它只是从文件 numbers.txt 中逐个读取每个数字，并按顺序将这些值存储到数组 numbers 中。

接下来，我们必须初始化频率数组：

```
int freq[MAXVAL+1];
for (i=0; i<MAXVAL+1; i++)
    freq[i] = 0;
```

现在，关键代码是统计数组 numbers 中每个值的频率。频率数组是编程中的一个标准概念。在数组的每个索引处，你记录该值出现的次数。例如，如果 freq[5] = 3，这意味着值 5 在数据中出现了三次。因此，每当我们看到一个值（称其为 x），就必须给 freq[x] 加一：

```
for (i = 0; i < SIZE; i++) {
    int x = numbers[i];
    freq[x]++;
}
```

这里的关键思想是，numbers[i] 是从文件中读取的值，因此这是我们要在数组 freq 中访问的索引，以表示我们已经看到了 numbers[i]。

通常，大多数程序员将此代码缩短为如下形式：

```
for (i = 0; i < SIZE; i++) {
    freq[numbers[i]]++;
}
```

这段代码完成后，还有一项任务：遍历这些数据（freq）以找出哪个数字出现次数最多。本质上，我们想找到 freq 中存储最大值的索引。

为此，我们将假设最佳答案是 0，然后如果看到更好的就更新它：

```
int numTimesSeen = freq[0];
int value = 0;
for (i=0; i<MAXVAL+1; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }
```

这是我们之前见过的一种标准技术，用于在一组数字中找到最大值（或最小值）。由于我们还需要跟踪索引，因此存储两个值：出现次数最多的值本身，以及它出现的次数。

从技术上讲，有一种方法可以用一个变量来完成此操作：

```
int curmode = 0;
```

```
for (i=1; i<1000; i++)
    if (freq[i] > freq[curmode])
        curmode = i;
```

此解决方案认识到，如果存储存储最大值的索引，则在必要时也可以检索该最大值。

顺便说一句，一组数字可能有多个众数。如果在我们这里的程序设计中发生这种情况，哪个众数会被识别为答案？

如果仔细看，你会发现只有在找到严格更大的值时才会更改 curmode。因此，结论是如果有多个众数，该程序将识别出这些众数中的最小值。如果将大于号改为大于或等于号，则代码将识别出众数中的最大值。

如果想要识别所有众数，则在知道每个众数出现的次数后，还需要再遍历一次数据。这留给读者作为练习。

```
#include <stdio.h>
#define SIZE 100
#define MAXVAL 999
int main() {
// Will store the raw data (numbers) here.
int numbers[SIZE];
// Open the array.
FILE *ifp;
ifp = fopen("numbers.txt","r");
// Read in all of the data into the array.
int i;
for (i=0; i<SIZE; i++)
    fscanf(ifp, "%d", &numbers[i]);
fclose(ifp);
// Initialising our frequency array.
int freq[MAXVAL+1];
for (i=0; i<MAXVAL+1; i++)
    freq[i] = 0;
// Update the freq. array by adding one to its count.
for (i = 0; i < SIZE; i++) {
    freq[ numbers[i] ]++;
}

// Currently, our most frequent value is 0.
int numTimesSeen = freq[0];
int value = 0;

// If we find a more frequent value, update.
for (i=1; i<MAXVAL+1; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }

printf("The most frequent value was %d.", value);
printf(" It appeared %d times.\n", numTimesSeen);

return 0;
}
```

现在，让我们用较小的一组值来跟踪此程序。考虑一个示例，其中 SIZE 为 7，MAXVAL 为 8。假设文件包含以下五个值：8、2、3、6、8 和 6。将值读入 numbers 数组并初始化 freq 数组后，我们有以下图示：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_317_0.png)

此时，我们进入关键循环：

```
for (i = 0; i < SIZE; i++) {
    freq[numbers[i]]++;
}
```

将 i 设置为 0 后，我们首先需要计算 numbers[i]，此时其值为 8。现在，考虑将此表达式替换为值 8，使整个语句读作

```
freq[8]++
```

这很明显，这将取 freq[8] 的当前值（即 0），并加一。完成此操作并将 i 递增到 1 后，我们有：

![](img/bbbd8c71a6bd5bba7787e429c04163d6_317_1.png)

此时，我们已经统计了一个数组值，频率数组显示到目前为止，我们没有看到 0 到 7 中的任何值，并且只看到 8 出现了一次。

我们再次进入循环并计算 numbers[1]，其值为 2。因此，我们必须执行的代码行等效于

```
freq[2]++;
```

这给变量 freq[2] 加一。一旦我们将 i 递增到 2，我们有：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | 2 | | | | | | |
| freq | 0 | 0 | 1 | 0 | 0 | 0 | 0 | 0 | 1 |

我们的频率数组现在表明，我们目前已经看到 2 出现了一次，8 出现了一次。再经过两次循环后，我们的变量状态如下：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | 4 | | | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 1 |

这表明到目前为止，我们已经看到一个 2、3、6 和 8。继续循环，当 i 等于 4 时，numbers[i] 计算结果为 8。因此，循环中的整行代码等效于

```
freq[8]++;
```

由于 freq[8] 当前为 1，此代码行将把它改为 2：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | | 5 | | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 1 | 0 | 2 |

这表明在处理前五个数字后，我们已经看到 2、3 和 6 各出现一次，8 出现两次。当此循环完成时，变量的状态如下：

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| numbers | 8 | 2 | 3 | 6 | 8 | 6 | 6 | | |
| i | | | | | | | 7 | | |
| freq | 0 | 0 | 1 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

现在我们准备好跟踪以下代码段：

```
// Currently, our most frequent value is 0.
int numTimesSeen = freq[0];
int value = 0;

// If we find a more frequent value, update.
for (i=1; i<MAXVAL; i++)
    if (freq[i] > numTimesSeen) {
        numTimesSeen = freq[i];
        value = i;
    }
```

在将 i 初始化为 1 后，我们的图示（不包括在整个代码段中保持不变的数组 numbers）如下：

请注意，在此代码段中，未访问数组 numbers。原因是此信息不再需要来解决问题。解决问题所需的一切都存储在数组 freq 中。

| 变量 | 值 |
|----------|-------|
| numTimesSeen | 0 |
| value | 0 |
| i | 1 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| freq | 0 | 0 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

当 i 为 1 时，我们进入循环并看到 freq[1]（即 0）不大于 numTimesSeen。因此，if 语句未被进入，我们将 i 递增到 2。当 i 为 2 时，我们现在查看 freq[2]，即 1。这确实大于 numTimesSeen，因此 if 语句触发，我们执行以下两行：

```
numTimesSeen = freq[i];
value = i;
```

第一行将 numTimesSeen 改为 freq[2]，即 1。第二行将 value 改为 i，即 2，然后我们将 i 递增到 3：

| 变量 | 值 |
|----------|-------|
| numTimesSeen | 1 |
| value | 2 |
| i | 3 |

| | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---|---|---|---|---|---|---|---|---|
| freq | 0 | 0 | 1 | 1 | 0 | 0 | 3 | 0 | 2 |

因此，此时，我们的程序存储出现次数最多的数字是 2，并且它出现了一次。接下来，我们将 i 设置为 3 来遍历循环。我们访问 freq[3]，即 1，并看到这不大于 numTimesSeen。因此，i 递增到 4。当我们查看 freq[4] 然后 freq[5] 时，这两个值都是
