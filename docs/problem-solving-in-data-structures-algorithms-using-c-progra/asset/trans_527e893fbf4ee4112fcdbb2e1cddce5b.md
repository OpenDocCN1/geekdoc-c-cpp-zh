

```c
if(nextNode && nextNode->value == value)
{
    currNode->next = nextNode->next;
    free(nextNode);
    return 1;
}
else
{
    currNode = nextNode;
}
}
return 0;
}
```

```c
int main()
{
    hashPtr myTable = HashInitialize(TABLE_SIZE);
    for (int i = 100; i < 110; i++)
        HashInsert(myTable, i);
    printf("search 100 :: %d \n", HashFind(myTable, 100));
    printf("remove 100 :: %d \n", HashDelete(myTable, 100));
    printf("search 100 :: %d \n", HashFind(myTable, 100));
    printf("remove 100 :: %d \n", HashDelete(myTable, 100));
    PrintHash(myTable, TABLE_SIZE);
}
```

**注意：** 需要注意的是，“跳跃步长”的大小必须使得表中的所有槽位最终都被占用。否则，表的一部分将未被使用。为了确保这一点，通常建议表大小为质数。这就是我们在示例中一直使用 11 的原因。

## 哈希中的问题

### 变位词求解器

变位词是通过重新排列另一个单词或短语的字母而形成的单词或短语。

示例 12.10：如果两个单词长度相同且字符相同，则它们是变位词。

```c
int isAnagram(char str1[], char str2[])
{
    int curr = 0;
    int size1 = strlen(str1);
    int size2 = strlen(str2);
    if (size1 != size2)
        return 0;
    hashPtr pHash = HashInitialize();
    while (str1[curr])
    {
        HashInsert(pHash, str1[curr]);
        curr++;
    }
    curr = 0;
    while (str2[curr])
    {
        if (!HashDelete(pHash, str2[curr]))
            return 0;
        curr++;
    }
    return 1;
}
```

### 删除重复项

### 在数字数组中删除重复项。

**解决方案：** 我们可以使用第二个数组或同一数组作为输出数组。在下面的示例中，使用哈希表来解决此问题。

### 示例 12.11：

```c
void removeDuplicate(char str[])
{
    int curr = 0, end = 0;
    int size = strlen(str);
    hashPtr pHash = HashInitialize();
    while (str[curr])
    {
        if (!HashFind(pHash, str[curr]))
        {
            str[end++] = str[curr];
            HashInsert(pHash, str[curr]);
        }
        curr++;
    }
    str[end] = '\0';
}
```

### 查找缺失项

### 示例 12.12：在整数列表中查找缺失的数字。

```c
int findMissing(int arr[], int size)
{
    int curr = 0;
    int n = size + 1;
    hashPtr pHash = HashInitialize();
    while (arr[curr])
    {
        HashInsert(pHash, arr[curr]);
        curr++;
    }
    for(curr = 1; curr <= n; curr++)
    {
        if (!HashFind(pHash, curr))
            return curr;
    }
    return 1;
}
```

### 打印重复项

示例 12.13：打印整数列表中的重复整数。

```c
void printRepeating(int arr[], int size)
{
    int i;
    hashPtr pHash = HashInitialize();

    printf("Repeating elements are ");
    for (i = 0; i < size; i++)
    {
        if (HashFind(pHash, arr[i]))
            printf(" %d ", arr[i]);
        else
            HashInsert(pHash, arr[i]);
    }
}
```

### 打印第一个重复项

示例 12.14：与上述问题相同，在此我们需要打印第一个重复的数字。查找第一个重复数字时应注意。它应该是重复的数字。例如 1,2,3,2,1。答案应该是 1，因为它是第一个重复的数字。

```c
void printFirstRepeating(int arr[], int size)
{
    int i;
    hashPtr pHash = HashInitialize();
    for (i = 0; i < size; i++)
    {
        HashInsert(pHash, arr[i]);
    }
    for (i = 0; i < size; i++)
    {
        HashDelete(pHash, arr[i]);
        if (HashFind(pHash, arr[i]))
        {
            printf("First Repeating number is : %d ", arr[i]);
            return;
        }
    }
}
```

## 练习

- 1. 设计一个数字（ID）生成器系统，生成 0-99999999（8 位数）之间的数字。
- 该系统应支持两个函数：
- a) int getNumber();
- b) int requestNumber();

getNumber() 函数应找出一个未分配的数字，然后将其标记为已分配并返回该数字。
requestNumber() 函数检查数字是否已分配。如果已分配则返回 0，否则将其标记为已分配并返回 1。

提示：您可以保留一个用于分配数字的计数器。每次调用 getNumber() 时，您将检查该数字是否已在哈希表中被分配。如果已分配，则增加计数器并再次检查。如果找到不在哈希表中的数字，则将其添加到哈希表并增加计数器。
requestNumber() 将在哈希表中查找该数字是否已被占用，如果已占用则返回 0，否则返回 1 并在哈希表中将该数字标记为已占用。

- 2. 给定一个大字符串，找出字符串中出现次数最多的单词。上述解决方案的时间复杂度是多少？
- 提示：-

- a. 创建一个哈希表，用于跟踪 <单词, 频率>
- b. 遍历字符串，通过向哈希表插入来跟踪单词频率。
- c. 当有新单词时，我们将其频率设为 1 插入哈希表。对于单词的所有重复，我们将增加频率。
- d. 我们可以在增加频率时跟踪出现次数最多的单词，查看这是否是出现次数最多的单词。
- e. 时间复杂度为 O(n)，其中 n 是字符串中的单词数量，空间复杂度为 O(m)，其中 m 是字符串中的唯一单词数量。

- 3. 在上述问题中，如果给你奥斯卡·王尔德（19世纪90年代最受欢迎的剧作家）的全部作品，该怎么办？

提示：-

- a. 谁知道有多少本书，让我们假设书籍数量很多，我们无法将所有内容放入内存。首先，我们需要一个流式库，以便可以逐节读取每个文档。然后我们需要一个分词器，它将向我们的程序提供单词。此外，我们需要某种字典，假设我们将使用哈希表。

- b. 你需要的是 - 1. 流式库分词器，2. 分词器 3. 哈希映射

方法：

- 1. 使用流式读取器查找给定单词的流

- 2. 对输入文本进行分词

- 3. 如果词干形式的单词在哈希映射中，则增加其频率计数，否则将频率为 1 的单词添加到哈希映射中

- c. 我们可以通过并行计算来提高性能。我们可以使用映射-缩减（MapReduce）来解决此问题。多个节点将读取和处理多个文档。处理完成后，我们可以使用缩减（Reduce）将它们合并。

- 4. 在上述问题中，如果我们想要在他著作中找到最常见的短语，该怎么办。

提示：- 我们可以保留 <短语, 频率> 哈希表，并执行与第 2 和第 3 问题相同的过程。

- 5. 为字符串编写哈希算法。

提示：使用 Horner 方法

```c
int hornerHash (char* key, int tableSize )
{
int size = strlen(key);
int h = 0;
int i;
for (i=0; i< size ; i++)
{
    h = (32 * h + key[i]) % tableSize;
}
return h;
}
```

- 6. 选择两种数据结构用于实现映射。描述查找、插入和删除操作。给出每种的时间和空间复杂度。给出每种的优缺点。
提示：-

- a) 链表
- I. 插入是 O(1)
- II. 删除是 O(1)
- III. 查找是 O(1) 辅助空间，最坏情况为 O(N)。
- IV. 优点：插入和删除速度快，可用于任何数据类型。
- V. 缺点：查找速度慢。

- b) 平衡搜索树（红黑树）
- I. 插入是 O(logn)
- II. 删除是 O(logn)
- III. 查找是 O(logn)
- IV. 优点：插入/删除和查找速度相当快。
- V. 缺点：数据需要定义顺序。

## 第 13 章：图

### 简介

在本章中，我们将学习图。图可以用于表示现实世界中许多有趣的事物。城市之间的航班，连接各个城镇和城市的杆。甚至我们每天为准备工作所采取的步骤序列，或者我们为成为计算机科学毕业生所修读的课程序列。一旦我们有了地图的良好表示，我们就可以使用标准图算法来解决现实生活中许多有趣的问题。

印度主要城市之间的航班连接也可以由下图表示。每个节点是一个城市，每个边是从一个城市到另一个城市的直达航班路径。你可能想从德里前往钦奈，如果将这些数据以良好的表示形式提供给计算机，通过图算法，计算机可能会提出从源到目的地的最短、最快或最便宜的路径。

![](img/d30fe075b79bcfb1f5ef7440f98517d8_460_0.png)

我们使用的 Google 地图也是一个由大量节点和边组成的大图。然后向用户建议最短和最快的路径。

### 图的定义

图由 G 表示，其中 G = (V, E)，V 是称为顶点的点的有限集合，E 是边的有限集合。

