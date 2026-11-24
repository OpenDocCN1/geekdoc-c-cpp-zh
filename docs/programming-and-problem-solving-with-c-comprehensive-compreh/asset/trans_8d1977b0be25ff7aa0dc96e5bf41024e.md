

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1276_0.png)

### 图 18.3. Print(data, 0, 4) 的执行

## 软件维护案例研究：用二分查找替换线性查找

### 维护任务
在第 13 章中，我们介绍了两种常应用于数组值的算法：排序和搜索。如果数组中的值已排序，则存在更好的搜索算法：二分查找。将第 13 章搜索示例中使用的顺序搜索替换为二分查找。

### 更改
以下是该程序的骨架，以提醒我们处理过程。要替换的函数原型和函数调用已加阴影。这些显然必须更改。

```cpp
bool Search(string words[], int numWords, string aWord);
// Post: Returns true if aWord is in words; false otherwise
```

```cpp
main ()
{
    // Declarations and definitions
    while (inFile)
    {
        numWords++;
        inFile >> words[numWords];
    }
    cout << "Enter a word; enter Quit to stop processing" << endl;
    cin >> aWord;
    while (aWord != "Quit")
    {
        if (Search(words, numWords, aWord))
            cout << aWord << " was found" << endl;
        else
            cout << aWord << " was not found" << endl;
        cout << "Enter a word; enter Quit to stop processing" << endl;
        cin >> aWord;
    }
}
```

还有其他需要更改的地方吗？是的：如果要使用二分查找算法，数组中的单词必须已排序。我们可以使用在第 13 章中编写的选择排序算法。唯一需要更改的是将要排序的值的数据类型从 int 改为 string。

### 二分查找算法
现在让我们来看二分查找算法本身。想想你如何在电话簿中查找一个名字，你就能了解到一种更快的搜索方法。让我们查找名字 "David"。我们将电话簿翻到中间，看到那里的名字以 M 开头。M 大于 D，因此我们搜索电话簿的前半部分，即包含 A 到 M 的部分。我们翻到前半部分的中间，看到那里的名字以 G 开头。G 大于 D，因此我们搜索这一部分的前半部分，即从 A 到 G。我们翻到这一部分的中间页面，发现那里的名字以 C 开头。C 小于 D，因此我们搜索这一部分的后半部分——即从 D 到 G——以此类推，直到只剩下包含名字 "David" 的单一页面。该算法在图 18.4 中有所说明。

如何将这种手工算法转换为对数组的操作？我们可以先定义两个整数值 first 和 last，它们界定了我们要查找的项目可能所在的数组位置。然后我们计算该范围内数组中中间项目（middle）的索引，并将该位置的值与我们要查找的值进行比较。如果值相同，我们就找到了要查找的内容。如果该位置的值更大，我们则在数组中从 first 到 middle-1 查找。

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1278_0.png)

### 图 18.4. 电话簿的二分查找

如果该位置的值更小，我们则在数组中从 middle+1 到 last 查找。我们如何知道该值不存在？当 first 大于 last 时，我们知道该项目不在数组中。

让我们用我们的问题来表达该算法：在单词数组中搜索一个单词。

```
BinarySearch (In: string words[], aWord, first, last)
Return value: Boolean

IF first > last
    Return false
ELSE
    Set middle to (first + last) / 2
    IF words[middle] is equal to aWord
        Return true
    ELSE
        IF words[middle] comes after aWord
            Search words[first]..words[middle-1]
        ELSE
            Search words[middle+1]..words[last]
```

这当然看起来像是一个递归解决方案。有两个基本情况：当我们找到项目时，和当我们知道它不存在时。一般情况是什么？有两种：当我们查看前半部分时，和当我们查看后半部分时。因此，两条语句 “Search ...” 变为对同一二分查找算法的调用，参数会变化。以下是修订后的程序和结果。

```cpp
//************************************************************
// This program reads words from a file, storing
// them into an array. The array is sorted.
// The user is prompted to enter a word. The program
// reports whether or not the word was in the array
// of words.
//************************************************************
#include <iostream>      // For ifstream
#include <fstream>       // For string class
#include <string>
using namespace std;
void sort(string grades[], int numGrades);
// Post: Values in grades have been put into numeric order
bool BinarySearch(string words[], string aWord, int first, int last);
// Post: Returns true if aWord is in words; false otherwise
int main ()
{
    ifstream inFile;
    inFile.open("Words.in");
    string words[30];
    int numWords = 0;
    string aWord;
    inFile >> words[0];
    while (inFile)
    {
        numWords++;
        inFile >> words[numWords];
    }
    sort(words, numWords);
    cout << "Enter a word; enter Quit to stop processing" << endl;
    cin >> aWord;
    while (aWord != "Quit")
    {
        if (BinarySearch(words, aWord, 0, numWords))
            cout << aWord << " was found" << endl;
        else
            cout << aWord << " was not found" << endl;
        cout << "Enter a word; enter Quit to stop processing" << endl;
        cin >> aWord;
    }
    return 0;
}
```

```cpp
//******************************
void sort(string grades[], int numGrades)
// Post: Straight selection sort has been used to sort the values
{
    string temp;
    int passCount;        // Outer loop control variable
    int searchIndex;      // Inner loop control variable
    int minIndex;         // Index of minimum so far

    for (passCount = 0; passCount < numGrades - 1; passCount++)
    {
        minIndex = passCount;
        // Find the index of the smallest component
        // In grades[passCount..numGrades-1]
        for (searchIndex = passCount + 1; searchIndex < numGrades;
             searchIndex++)
            if (grades[searchIndex] < grades[minIndex])
                // Swap data[minIndex] and data[passCount]
                temp = grades[minIndex];
        grades[minIndex] = grades[passCount];
        grades[passCount] = temp;
    }
}
```

```cpp
//******************************
bool BinarySearch(string words[], string aWord, int first, int last)
// Binary search is used
{
    int middle;
    if (first > last)
        return false;
    else
    {
        middle = (first + last) / 2;
        if (words[middle] == aWord)
            return true;
        else
            if (words[middle] > aWord)
                return BinarySearch(words, aWord, first, middle-1);
            else
                return BinarySearch(words, aWord, middle+1, last);
    }
}
```

输入文件：Words.in

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1281_0.png)

交互输入：

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1281_1.png)

### 快速检查

- 18.4.1 在编写输出数组中值的递归算法时，你会使用什么作为基本情况？一般情况是什么？（第 969–970 页）
- 18.4.2 什么是尾递归？（第 971 页）
- 18.4.3 尾递归通常表明关于问题的什么？（第 971 页）

## 18.5 使用指针变量的递归

打印一维数组的递归算法本可以使用迭代更容易地实现。现在我们来看两种无法更容易地用迭代处理的算法：以逆序打印链表和创建链表的副本。我们将列表的外部指针称为 listPtr。

### 以逆序打印动态链表

![](img/bd41361c8cd4e736eeb035c1237fbe0f_1282_0.png)

按从第一个到最后一个的顺序打印链表很容易。我们将运行指针（ptr）设置为等于 listPtr，并遍历列表直到 ptr 变为 NULL。

```
Print List (In: listPtr)

Set ptr to listPtr
WHILE ptr is not NULL
   Print ptr->link
Set ptr to ptr->link
```

