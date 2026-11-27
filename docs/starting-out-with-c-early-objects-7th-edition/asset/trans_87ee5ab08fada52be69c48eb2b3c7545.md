

```
// Find the largest value in the vector;
iter = max_element(numbers.begin(), numbers.end());
cout << "The largest value in the vector is "
     << *iter << endl;

// Find the smallest value in the vector.
iter = min_element(numbers.begin(), numbers.end());
cout << "The smallest value in the vector is "
     << *iter << endl;

return 0;
}
```

程序输出
向量中的值为：
1 2 4 8
向量中的最大值是 8
向量中的最小值是 1

程序 16-17 演示了 find 算法。
程序 16-17

```cpp
// This program demonstrates the STL find algorithm.
#include <iostream>
#include <vector> // Needed to declare the vector
#include <algorithm> // Needed for the find algorithm
using namespace std;

int main()
{
   int count; // Loop counter
   vector<int> numbers; // A vector of integers
   vector<int>::iterator iter; // Iterator

   // Store some numbers in the vector
   for (count = 0; count < 10; count++)
      numbers.push_back(count);

   // Display the numbers in the vector
   cout << "The numbers in the vector are:\n";
   for (iter = numbers.begin(); iter != numbers.end(); iter++)
      cout << *iter << " ";
   cout << endl << endl;

   // Find 7 in the vector
   iter = find(numbers.begin(), numbers.end(), 7);
   cout << "The value searched for is " << *iter << endl;
   return 0;
}
```

程序输出
向量中的数字为：
0 1 2 3 4 5 6 7 8 9
输入要搜索的值：7
被搜索的值是 7

程序 16-16 演示了 for_each 算法。
程序 16-16

```cpp
// This program demonstrates the for_each algorithm
#include <iostream>
#include <vector> // Needed to declare the vector
#include <algorithm> // Needed for the for_each algorithm
using namespace std;

// Function prototype
void doubleValue(int &);

int main()
{
    vector<int> numbers;
    vector<int>::iterator iter;

    // Store some numbers in the vector.
    for (int x = 0; x < 10; x++)
        numbers.push_back(x);

    // Display the numbers in the vector.
    cout << "The numbers in the vector are:\n";
    for (iter = numbers.begin(); iter != numbers.end(); iter++)
        cout << *iter << " ";
    cout << endl;

    // Double the values in the vector.
    for_each(numbers.begin(), numbers.end(), doubleValue);
}
// Display the numbers in the vector again.
cout << "Now the numbers in the vector are:\n";
for (iter = numbers.begin(); iter != numbers.end(); iter++)
    cout << *iter << " ";
cout << endl;

return 0;
}
//***************************************************************
// Function doubleIt. This function accepts an int *
// argument by its argument. The value of the argument *
// is doubled. *
//***************************************************************
void doubleIt(int &val)
{
    val *= 2;
}
```

程序输出
向量中的数字为：
1 2 3 4 5 6 7 8 9 10
向量区域中有多少个数字
向量区域中有 10 个数字

在程序 16-13 中，以下语句调用 for_each：
for_each(numbers.begin(), numbers.end(), display);
第一个和第二个参数指定元素范围。在此情况下，范围是整个向量。第三个参数是函数名。for_each 算法对范围中的每个元素调用一次该函数，并将元素作为参数传递给该函数。
本节程序通过演示如何使用向量和迭代器，简要介绍了如何使用 STL。在其余章节中，您将看到如何使用其他 STL 容器、迭代器和算法的具体示例。

## 16.6 将所有内容整合在一起：单词变换游戏

一位软件企业家正在为儿童设计一款教育类单词游戏。玩游戏的孩子会得到两个单词，并必须判断是否可以通过重新排列第一个单词中的字母来组成第二个单词。程序接下来的操作取决于两个单词之间的关系以及游戏规则。

当给出两个单词时，孩子可能会声称将第一个单词转换为第二个单词是可能的。在这种情况下，程序会要求孩子展示正确的单词序列。然后孩子会说出以第一个单词开头、以第二个单词结尾的单词。如果序列中的每个单词都是前一个单词的前驱或后继，则该序列是变换的可接受证明。例如，序列 tope, top, tap, stop, sop, sep, sept 证明单词 tope 可以转换为单词 sept。

如果无法从前驱或后继单词通过交换一对相邻字母来获得某个单词，则证明序列会被拒绝。如果序列中的第一个单词不是被测试单词对中的第一个单词，或者序列中的最后一个单词不是该单词对中的第二个单词，则序列会被拒绝，游戏进入下一轮，但孩子不得分。

孩子可能会观察到转换是不可能的。如果孩子的回答正确，孩子得一分，游戏进入下一轮。如果孩子的回答错误且转换是可能的，孩子不得分。在这种情况下，程序必须在进入游戏下一轮之前显示一个正确的证明序列。

该游戏核心程序必须执行多项任务：

- 1. 有效答案必须能够判断给定单词对中的一个单词是否可以转换为另一个单词；
- 2. 给定单词对中的一个单词必须能够判断一个单词是否是通过交换另一个单词中的一对相邻字母而得到的。
- 3. 程序必须能够在一个单词可以转换为另一个单词时生成证明序列。

我们如何编写一个为单词对生成证明序列的程序？一个想法是以第一个单词作为当前单词，然后尝试找到一个可以通过单次编辑获得的相邻单词。重复此策略将生成一个单词序列。如果当前单词最终变成目标单词，我们就得到了一个证明序列。如果不是，我们必须尝试另一个序列。

这个想法容易想到，但难以实现。另一种方法涉及排序。如果两个单词之间存在转换，那么这两个单词必须相等。此外，如果我们使用一种通过交换相邻字母来工作的排序方法，那么从每个原始单词到同一单词的交换序列将被执行。例如，对 tops 和 spot 进行排序会得到相同的排序 opt，对应的序列为 tops, opts, opt 和 spot, pot, opt, opt。

请注意，第二个序列是从 opt 到 spot 的逆序序列。通过将第一个序列与第二个序列的逆序拼接，并去除中间的重复项，我们得到从 tops 到 spot 的证明序列：spot, tops, opts, opt, spot, pot, past, post。

让我们考虑与实施此计划相关的一些细节。与其在排序过程中保存生成的中间单词列表，不如仅保存排序执行的转置。我们通过为排序算法交换的字符位置对 (i, i+1) 中的每个索引 i 来实现这一点。一种著名的冒泡排序算法。一个函数

```
void(char *str[], int size, voidcompare(strcmp))
```

用于在对给定大小的字符数组进行排序的同时保存排序过程中对数组执行的转置列表。对两个单词都进行排序后，将上述描述的两个转置列表应用于第一个单词的副本。程序将确定每个转置的适用性并将其打印。此策略在以下程序中实现。

### 程序 16-19

```cpp
// This program solves the word transformation puzzle.
#include <iostream>
#include <string>
#include <vector>
#include <algorithm>
using namespace std;

// Prototype
void prototype(char str1[], int size, vector<int>& transpositions)
{
int main()
{
    // The two words and a copy of the first word
    char word1[] = "spots";
    char str1copy[] = "spots";
    char str2[] = "stop";

    // These vectors hold the list of transpositions
    vector<int> transpose1;
    vector<int> transpose2;

    // Sort the words
    sort(str1, str1 + sizeof(str1) - 1);
    sort(str2, str2 + sizeof(str2) - 1);

    // Apply the first list of transpositions
    cout << "The first word is: " << str1 << endl;
    cout << "The second word is: " << str2 << endl;
    sort(str1, 4, transpose1);
    sort(str2, 4, reverse(transpose2));

    // Apply the first list of transpositions
    cout << "The transformation steps are: " << endl;
    cout << "exit" << endl;
}
}
```

