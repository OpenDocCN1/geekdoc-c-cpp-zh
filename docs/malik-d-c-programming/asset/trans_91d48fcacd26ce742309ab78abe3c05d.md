

## 示例 21-18

```cpp
//STL Functions find_end and find_first_of

#include <iostream>
#include <algorithm>
#include <iterator>

using namespace std;

int main()
{
    int list1[10] = {12, 34, 56, 21, 34,
                     78, 34, 56, 12, 25};    //Line 1
    int list2[2] = {34, 56};                  //Line 2
    int list3[3] = {56, 21, 35};              //Line 3
    int list4[5] = {33, 48, 21, 34, 73};      //Line 4

    int* location;                            //Line 5

    ostream_iterator<int> screenOut(cout, " "); //Line 6

    cout << "Line 7: list1: ";
    copy(list1, list1 + 10, screenOut);       //Line 8
    cout << endl;                             //Line 9

    cout << "Line 10: list2: ";
    copy(list2, list2 + 2, screenOut);        //Line 10
    cout << endl;                             //Line 11

    //find_end
    location = find_end(list1, list1 + 10,
                        list2, list2 + 2);    //Line 13

    if (location != list1 + 10)               //Line 14
        cout << "Line 15: list2 is found in list 1. "
             << "The last occurrence of "
             << "list2 in list 1 is at position "
             << (location - list1) << endl;   //Line 15
    else                                      //Line 16
        cout << "Line 17: list2 is not in list1."
             << endl;                         //Line 17

    cout << "Line 18: list3: ";
    copy(list3, list3 + 3, screenOut);        //Line 19
    cout << endl;                             //Line 20

    location = find_end(list1, list1 + 10,
                        list3, list3 + 3);    //Line 21

    if (location != list1 + 10)
        cout << "Line 23: list3 is found in list1. "
             << "The last occurrence of list3 in "
             << "list 1 is at position "
             << (location - list1) << endl;        //Line 23
    else                                    //Line 24
        cout << "Line 25: list3 is not in list1."
             << endl;                            //Line 25

    //find_first_of
    cout << "Line 26: list4: ";                //Line 26
    copy(list4, list4 + 5, screenOut);         //Line 27
    cout << endl;                              //Line 28

    location = find_first_of(list1, list1 + 10,
                             list4, list4 + 5);  //Line 29

    if (location != list1 + 10)                //Line 30
        cout << "Line 31: The first element "
             << *location << " of list4 is found in "
             << " list 1 at position "
             << (location - list1) << endl;     //Line 31
    else                                    //Line 32
        cout << "Line 33: No element of list4 is "
             << "in list1." << endl;            //Line 33

    return 0;
}
```

### 示例运行：

- 第 7 行：list1: 12 34 56 21 34 78 34 56 12 25
- 第 10 行：list2: 34 56
- 第 15 行：在列表 1 中找到了 list2。list2 的最后一次出现
- list2 在列表 1 中位于位置 6
- 第 18 行：list3: 56 21 35
- 第 25 行：list3 不在 list1 中。
- 第 26 行：list4: 33 48 21 34 73
- 第 31 行：list4 的第一个元素 34 在
- 列表 1 中位于位置 1

第 1 至 4 行的语句创建并初始化 int 数组 list1、list2、list3 和 list4。第 5 行和第 6 行的语句分别声明一个 int 指针和一个 ostream 迭代器。第 8 行和第 11 行的语句输出 list1 和 list2 的值。（在输出中，请参见标记为第 7 行和第 10 行的行。）第 13 行的语句使用函数 find_end 查找 list2 作为子序列在 list1 中的最后一次出现。list2 在 list1 中的最后一次出现从位置 6 开始（即第七个元素）。第 14 至 17 行的语句输出搜索结果。（在输出中，请参见第 15 行。）第 19 行的语句输出 list3。第 21 行的语句使用函数 find_end 查找 list3 作为子序列在 list1 中的最后一次出现。因为 list3 不作为子序列出现在 list1 中，所以搜索不成功。

第 27 行的语句输出 list4。第 29 行的语句使用函数 find_first_of 查找 list1 中 list4 的第一个元素也是 list1 元素的位置。list4 的第一个元素（也是 list1 的元素）是 33。它在 list1 中的位置是 1，即 list1 的第二个元素。第 30 至 33 行的语句输出搜索结果。（在输出中，请参见第 31 行。）

## 函数 remove、remove_if、remove_copy 和 remove_copy_if

函数 remove 用于从序列中删除某些元素，函数 remove_if 用于根据某些标准从序列中删除元素。函数 remove_copy 将序列的元素复制到另一个序列中，排除第一个序列中的某些元素。同样，函数 remove_copy_if 将序列的元素复制到另一个序列中，根据某些标准排除第一个序列中的某些元素。这些函数定义在头文件 algorithm 中。

函数 remove 和 remove_if 的原型如下：

```
template <class forwardIt, class Type>
forwardIt remove(forwardIt first, forwardIt last,
                 const Type& value);
```

```
template <class forwardIt, class unaryPredicate>
forwardIt remove_if(forwardIt first, forwardIt last,
                    unaryPredicate op);
```

函数 remove 删除范围 first...last-1 中给定元素的每个出现。要删除的元素作为第三个参数传递给此函数。函数 remove_if 删除范围 first...last-1 中 op(element) 为 true 的那些元素。这两个函数都返回 forwardIt，它指向新元素范围中最后一个元素之后的位置。这些函数不修改容器的大小；事实上，元素被移动到容器的开头。例如，如果序列是 {3, 7, 2, 5, 7, 9} 且要删除的元素是 7，那么删除 7 后，得到的序列是 {3, 2, 5, 9, 9, 9}。函数 remove 返回指向元素 9（即 5 之后的元素）的指针。

示例 21-18 中的程序进一步说明了此返回 forwardIt 的重要性。（参见第 8、10、12 和 14 行。）

现在让我们看看函数 remove_copy 和 remove_copy_if 的原型。

```
template <class inputIt, class outputIt, class Type>
outputIt remove_copy(inputIt first1, inputIt last1,
                     outputIt destFirst, const Type& value);
```

```
template <class inputItr, class outputItr, class unaryPredicate>
outputItr remove_copy_if(inputItr first1, inputItr last1,
outputItr destFirst,
unaryPredicate op);
```

函数 remove_copy 将范围 first1...last1-1 中的所有元素（除了由 value 指定的元素）复制到从位置 destFirst 开始的序列中。同样，函数 remove_copy_if 将范围 first1...last1-1 中的所有元素（除了 op(element) 为 true 的元素）复制到从位置 destFirst 开始的序列中。这两个函数都返回一个 outputItr，它指向最后一个复制元素之后的位置。

示例 21-19 中的程序展示了如何使用函数 remove、remove_if、remove_copy 和 remove_copy_if。

## 示例 21-19

```cpp
// STL Functions remove, remove_if, remove_copy, and
// remove_copy_if

#include <iostream>
#include <cctype>
#include <algorithm>
#include <iterator>
#include <vector>

using namespace std;

bool lessThanEqualTo50(int num);

int main()
{
 char cList[10] = {'A', 'a', 'A', 'B', 'A',
 'c', 'D', 'e', 'F', 'A'}; //Line 1

 vector<char> charList(cList, cList + 10); //Line 2
 vector<char>::iterator lastElem, newLastElem; //Line 3

 ostream_iterator<char> screen(cout, " "); //Line 4

 cout << "Line 6: Character list: "; //Line 5
 copy(charList.begin(), charList.end(), screen); //Line 6
 cout << endl;

 //remove
 lastElem = remove(charList.begin(),
 charList.end(), 'A'); //Line 8

 cout << "Line 9: Character list after "
 << "removing A: " //Line 9
```

