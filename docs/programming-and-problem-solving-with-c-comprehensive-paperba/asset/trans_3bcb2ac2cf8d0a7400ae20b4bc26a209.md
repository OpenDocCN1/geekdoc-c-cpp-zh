

## 软件维护案例研究：用二分查找替换线性查找

维护任务：在第13章中，我们介绍了两种常应用于数组值的算法：排序和搜索。如果数组中的值已排序，则有一种更好的搜索算法：二分查找。将第13章搜索示例中使用的顺序搜索替换为二分查找。

更改：以下是该程序的骨架，以提醒我们处理过程。要替换的函数原型和函数调用已着色。这些显然必须更改。

```
bool Search(string words[], int numWords, string aWord);
// Post: Returns true if aWord is in words; false otherwise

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

是否还有其他地方需要更改？是的：如果要使用二分查找算法，数组中的单词必须已排序。我们可以使用在第13章中编写的选择排序算法。所需的唯一更改是将要排序的值的数据类型从 int 改为 string。

二分查找算法：现在让我们来看二分查找算法本身。想想你如何在电话簿中查找一个名字，你就能想到一种更快的搜索方法。让我们来查找名字“David”。我们将电话簿翻到中间，看到那里的名字以 M 开头。M 大于 D，所以我们搜索电话簿的前半部分，即包含 A 到 M 的部分。我们翻到前半部分的中间，看到那里的名字以 G 开头。G 大于 D，所以我们搜索这一部分的前半部分，即从 A 到 G。我们翻到这一部分的中间页，发现那里的名字以 C 开头。C 小于 D，所以我们搜索这一部分的后半部分——即从 D 到 G——以此类推，直到只剩下包含名字“David”的那一页。该算法在图 18.4 中有所说明。

如何将这种手工算法转换为对数组的操作？我们可以定义两个整数值 first 和 last，它们界定了我们要查找的项目可能所在的数组位置。然后我们计算括号部分数组中中间项 [middle] 的索引，并将该位置的值与我们要查找的值进行比较。如果值相同，我们就找到了要查找的内容。如果该位置的值更大，我们则在数组中从 first 查找到 middle-1。

![](img/072322c3be4443731901ac3fb2a79d1a_1000_0.png)

### 图 18.4 对电话簿进行二分查找

如果该位置的值更小，我们则在数组中从 middle+1 查找到 last。我们如何知道值不在那里？当 first 大于 last 时，我们知道该项目不在数组中。让我们用我们的问题来表达该算法：在单词数组中搜索一个单词。

```
BinarySearch (in string words[], aWord, first, last)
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

这当然看起来像是一个递归解决方案。有两个基本情况：当我们找到项目时，和当我们知道它不在那里时。一般情况是什么？有两种：当我们在前半部分查找时，和当我们在后半部分查找时。因此，两个语句 "Search ..." 变为对同一二分查找算法的调用，参数会变化。以下是修订后的程序和结果。

```
// This program reads words from a file, storing
// them into an array. The array is sorted.
// The user is prompted to enter a word. The program
// reports whether or not the word was in the array
// of words.
//
#include <iostream>
#include <fstream>   // For ifstream
#include <string>    // For string class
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

void sort(string grades[], int numGrades)
// Post: Straight selection sort has been used to sort the values
{
    string temp;
    int passCount; // Outer loop control variable
    int searchIndex; // Inner loop control variable
    int minIndex; // Index of minimum so far
    for (passCount = 0; passCount < numGrades - 1; passCount++)
    {
        minIndex = passCount;
        // Find the index of the smallest component
        // in grades[passCount..numGrades-1]
        for (searchIndex = passCount + 1; searchIndex < numGrades;
            searchIndex++)
        if (grades[searchIndex] < grades[minIndex])
            minIndex = searchIndex;
        // Swap data[minIndex] and data[passCount]
        temp = grades[minIndex];
        grades[minIndex] = grades[passCount];
        grades[passCount] = temp;
    }
}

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
```

输入文件：Words.in

```
red
blue
gold
yellow
black
silver
purple
green
violet
orange
white
```

交互输入：

```
Enter a word; enter Quit to stop processing
green
green was found
Enter a word; enter Quit to stop processing
gray
gray was not found
Enter a word; enter Quit to stop processing
red
red was found
Enter a word; enter Quit to stop processing
white
white was found
Enter a word; enter Quit to stop processing
Quit
```

## 18.5 使用指针变量的递归

使用递归算法打印一维数组本可以用迭代更容易地实现。现在我们来看两种用迭代更难处理的算法：以逆序打印链表和创建链表的副本。我们将列表的外部指针称为 `listPtr`。

### 以逆序打印动态链表

![](img/072322c3be4443731901ac3fb2a79d1a_1004_0.png)

从头到尾按顺序打印链表很容易。我们将运行指针 (`ptr`) 设置为等于 `listPtr`，并遍历列表，直到 `ptr` 变为 NULL。

```
Print List (in listPtr)
Get ptr to listPtr
WHILE ptr is not NULL
  Print ptr->component
  Set ptr to ptr->link
```

要以逆序打印列表，我们必须先打印最后一个节点中的值，然后打印倒数第二个节点中的值，以此类推。表达这一过程的另一种方式是说，在打印其后所有节点的值之前，我们不打印某个值。我们可以将此过程可视化为：第一个节点转向其邻居并说：“告诉我你何时打印了你的值。然后我会打印我的值。”第二个节点对其邻居说：“告诉我你何时打印了你的值。然后我会打印我的值。”那个节点又对其邻居说同样的话，以此类推，直到没有东西可打印。

因为邻居的数量越来越小，我们似乎有递归解决方案的雏形。当运行指针为 NULL 时，到达列表末尾。发生这种情况时，最后一个节点可以打印其值并将消息发回给前一个节点。该节点随后可以打印其值并将消息发回给前一个节点，以此类推。

```
RevPrint (in listPtr)
IF listPtr is not NULL
  RevPrint rest of nodes in list
  Print current node in list
```

