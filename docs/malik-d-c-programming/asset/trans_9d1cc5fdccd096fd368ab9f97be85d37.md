
算法 rotate_copy 是 rotate 和 copy 的组合。也就是说，源的元素按旋转顺序被复制到目标位置。源不会被修改。实现该算法的函数原型是：

```
template <class forwardIt, class outputIt>
outputIt rotate_copy(forwardIt first, forwardIt middle,
outputIt destFirst);
```

范围 first...last-1 中的元素按旋转顺序复制到从 destFirst 开始的目标范围中，使得范围 first...last-1 中由 middle 指定的元素成为目标的第一个元素。该函数还返回目标中最后一个被复制元素之后的位置。

算法 reverse、reverse_copy、rotate 和 rotate_copy 包含在头文件 algorithm 中。示例 21-24 中的程序说明了如何使用这些算法。

## 示例 21-24

```
//STL Functions: reverse, reverse_copy, rotate, and rotate_copy
#include <iostream>
#include <algorithm>
#include <iterator>
#include <list>

using namespace std;

int main()
{
    int temp[10] = { 1, 3, 5, 7, 9, 0, 2, 4, 6, 8 }; //Line 1
    list<int> intList(temp, temp + 10); //Line 2
    list<int> resultList; //Line 3
    list<int>::iterator listItr; //Line 4
    ostream_iterator<int> screen(cout, " "); //Line 5
    cout << "Line 6: intList: "; //Line 6
    copy(intList.begin(), intList.end(), screen); //Line 7
    cout << endl; //Line 8
    //reverse
    reverse(intList.begin(), intList.end()); //Line 9
    cout << "Line 10: intList after reversal: "; //Line 10
    copy(intList.begin(), intList.end(), screen); //Line 11
    cout << endl; //Line 12
    //reverse_copy
    reverse_copy(intList.begin(), intList.end(),
                 back_inserter(resultList));        //Line 13

    cout << "Line 14: resultList: ";
    copy(resultList.begin(), resultList.end(),
         screen);                                  //Line 15
    cout << endl;                                   //Line 16

    listItr = intList.begin();                      //Line 17
    listItr++;                                      //Line 18
    listItr++;                                      //Line 19

    cout << "Line 20: intList before rotating: ";
    copy(intList.begin(), intList.end(), screen);   //Line 21
    cout << endl;                                   //Line 22

    //rotate
    rotate(intList.begin(), listItr, intList.end()); //Line 23

    cout << "Line 24: intList after rotating: ";
    copy(intList.begin(), intList.end(), screen);   //Line 25
    cout << endl;                                   //Line 26

    //rotate_copy
    resultList.clear();                             //Line 27

    rotate_copy(intList.begin(), listItr,
                intList.end(),
                back_inserter(resultList));         //Line 28

    cout << "Line 29: intList after rotating and "
         << "copying:\n"
         << "";                                     //Line 29
    copy(intList.begin(), intList.end(), screen);   //Line 30
    cout << endl;                                   //Line 31

    cout << "Line 32: resultList after rotating "
         << "and copying:\n"
         << "";                                     //Line 32
    copy(resultList.begin(), resultList.end(),
         screen);                                  //Line 33
    cout << endl;                                   //Line 34

    resultList.clear();                             //Line 35

    rotate_copy(intList.begin(),
                find(intList.begin(), intList.end(), 6),
                intList.end(),
                back_inserter(resultList));         //Line 36

    cout << "Line 37: resultList after rotating and "
         << "copying:\n"
         << "" << "";                 //Line 37
    copy(resultList.begin(), resultList.end(), screen); //Line 38
    cout << endl;                                     //Line 39

    return 0;
}
```

示例运行：
第 6 行: intList: 1 3 5 7 9 0 2 4 6 8
第 10 行: intList 反转后: 8 6 4 2 0 9 7 5 3 1
第 14 行: resultList: 1 3 5 7 9 0 2 4 6 8
第 20 行: 旋转前的 intList: 8 6 4 2 0 9 7 5 3 1
第 24 行: 旋转后的 intList: 4 2 0 9 7 5 3 1 8 6
第 29 行: 旋转并复制后的 intList:
4 2 0 9 7 5 3 1 8 6
第 32 行: 旋转并复制后的 resultList:
resultList 旋转后:
9 7 5 3 1 8 6 4
第 37 行: 旋转并复制后的 resultList:
6 4 2 0 9 7 5 3 1 8

## 函数 count、count_if、max、max_element、min、min_element 和 random_shuffle

算法 count 统计给定范围中给定值出现的次数。实现该算法的函数原型是：

```
template <class InputIt, class Type>
iterator_traits<InputIt>::difference_type
count(InputIt first, InputIt last, const Type& value);
```

函数 count 返回参数 value 指定的值在范围 first...last-1 中出现的次数。

算法 count_if 统计给定范围中满足特定条件的给定值出现的次数。实现该算法的函数原型是：

```
template <class InputIt, class UnaryPredicate>
iterator_traits<InputIt>::difference_type
count_if(InputIt first, InputIt last, UnaryPredicate op);
```

函数 count_if 返回范围 first...last-1 中使 op(elemRange) 为 true 的元素个数。

算法 max 用于确定两个值中的最大值。它有两种形式，如下面的原型所示：

```
template <class Type>
const Type& max(const Type& aVal, const Type& bVal);
```

```
template <class Type, class compare>
const Type& max(const Type& aVal, const Type& bVal, compare comp);
```

第一种形式使用与 Type 关联的大于运算符。第二种形式使用由 comp 指定的比较操作。

算法 max_element 用于确定给定范围中的最大元素。该算法有两种形式，如下面的原型所示：

```
template <class forwardIt>
forwardIt max_element(forwardIt first, forwardIt last);
```

```
template <class forwardIt, class compare>
forwardIt max_element(forwardIt first, forwardIt last,
compare comp);
```

第一种形式使用范围 first...last-1 中元素数据类型关联的大于运算符。第二种形式使用由 comp 指定的比较操作。两种形式都返回指向范围 first...last-1 中包含最大值的元素的迭代器。

算法 min 用于确定两个值中的最小值。它有两种形式，如下面的原型所示：

```
template <class Type>
const Type& min(const Type& aVal, const Type& bVal);
```

```
template <class Type, class compare>
const Type& min(const Type& aVal, const Type& bVal, compare comp);
```

第一种形式使用与 Type 关联的小于运算符。第二种形式使用由 comp 指定的比较操作。

算法 min_element 用于确定给定范围中的最小元素。该算法有两种形式，如下面的原型所示：

```
template <class forwardIt>
forwardIt min_element(forwardIt first, forwardIt last);
```

```
template <class forwardIt, class compare>
forwardIt min_element(forwardIt first, forwardIt last,
compare comp);
```

第一种形式使用范围 first...last-1 中元素数据类型关联的小于运算符。第二种形式使用由 comp 指定的比较操作。两种形式都返回指向范围 first...last-1 中包含最小值的元素的迭代器。

算法 random_shuffle 用于随机排序给定范围中的元素。该算法有两种形式，如下面的原型所示：

```
template <class randomAccessIt>
void random_shuffle(randomAccessIt first,
                    randomAccessIt last);
```

```
template <class randomAccessIt, class randomAccessGenerator>
void random_shuffle(randomAccessIt first,
                    randomAccessIt last,
                    randomAccessGenerator rand);
```

第一种形式使用均匀分布随机数生成器重新排序范围 first...last-1 中的元素。第二种形式使用随机数生成函数对象或函数指针重新排序范围 first...last-1 中的元素。

示例 21-25 说明了如何使用这些函数。

## 示例 21-25

```
//STL Functions count, count_if, min_element,
// max_element, random_shuffle
//
#include <iostream>
#include <cctype>
#include <algorithm>
#include <iterator>
#include <vector>

using namespace std;

void doubleNum(int num);

int main()
{
   char cList[10] = {'Z', 'a', 'Z', 'B', 'Z',
                     'c', 'D', 'e', 'F', 'Z'};   //Line 1

   vector<char> charList(cList, cList + 10);   //Line 2

   ostream_iterator<char> screen(cout, " ");   //Line 3

   cout << "Line 4: charlist: ";                  //Line 4
   copy(charList.begin(), charList.end(), screen); //Line 5
   cout << endl;                                //Line 6

   //count
   int noOfZs = count(charList.begin(),
                      charList.end(), 'Z');     //Line 7
```
