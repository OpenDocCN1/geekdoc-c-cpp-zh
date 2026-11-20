

```cpp
int main()
{
    vector<int> vecList(8);              //Line 1
    ostream_iterator<int> screen(cout, " "); //Line 2
    generate(vecList.begin(), vecList.end(), nextNum); //Line 3
    cout << "Line 4: vecList after filling with "
         << "numbers: ";                 //Line 4
    copy(vecList.begin(), vecList.end(), screen); //Line 5
    cout << endl;                        //Line 6
    generate_n(vecList.begin(), 3, nextNum); //Line 7
    cout << "Line 8: vecList after filling the "
         << "first three elements" << endl //Line 8
         << " with the next number: "; //Line 8
    copy(vecList.begin(), vecList.end(), screen); //Line 9
    cout << endl;                        //Line 10
    return 0;
}
int nextNum()
{
    static int n = 1;
    return n++;
}
```

### 示例运行

第 4 行：vecList 填充数字后：1 2 3 4 5 6 7 8
第 8 行：vecList 填充前三个元素后
     与下一个数字一起：9 10 11 4 5 6 7 8

本程序包含一个带返回值的函数 nextNum，其中含有一个初始化为 1 的静态变量 n。调用此函数会返回 n 的当前值，然后递增 n 的值。因此，第一次调用 nextNum 返回 1，第二次调用返回 2，依此类推。

第 1 行和第 2 行的语句将 vecList 声明为大小为 8 的序列容器，将 screen 声明为以 cout 初始化且分隔符为空格字符的 ostream 迭代器。第 3 行的语句使用函数 generate，通过依次调用函数 nextNum 来填充 vecList。请注意，第 3 行语句执行后，nextNum 的静态变量 n 的值为 9。第 5 行的语句输出 vecList 的元素。第 7 行的语句调用函数 generate_n，通过三次调用函数 nextNum 来填充 vecList 的前三个元素。起始位置是 vecList.begin()，即 vecList 的第一个元素，要填充的元素个数为 3，由 generate_n 的第二个参数给出（参见第 7 行）。第 9 行的语句输出 vecList 的元素。

## 查找函数 find、find_if、find_end 和 find_first_of

函数 find、find_if、find_end 和 find_first_of 用于在给定范围中查找元素。这些函数定义在头文件 algorithm 中。函数 find 和 find_if 的原型如下：

```
template <class inputItr, class size, class Type>
inputItr find(inputItr first, inputItr last,
       const Type& searchValue);
```

```
template <class inputItr, class unaryPredicate>
inputItr find_if(inputItr first, inputItr last, unaryPredicate op);
```

函数 find 在元素范围 first...last-1 中搜索元素 searchValue。如果在范围中找到 searchValue，则函数返回找到 searchValue 的位置；否则，返回 last。函数 find_if 在元素范围 first...last-1 中搜索使 op(rangeElement) 为 true 的元素。如果找到满足 op(rangeElement) 为 true 的元素，则返回在给定范围中找到该元素的位置；否则，返回 last。

示例 21-17 中的程序说明了如何使用函数 find 和 find_if。

## 示例 21-17

```
//STL Functions find and find_if
#include <iostream>
#include <cctype>
#include <algorithm>
#include <iterator>
#include <vector>

using namespace std;

int main()
{
   char clist[10] = {'a', 'i', 'C', 'd', 'e',
                     'f', 'o', 'H', 'u', 'j'};   //Line 1

   vector<char> charlist(clist, clist + 10);   //Line 2
```

```
ostream_iterator<char> screen(cout, " "); //Line 3
cout << "Line 4: Character list: "; //Line 4
copy(charlist.begin(), charlist.end(), screen); //Line 5
cout << endl; //Line 6
vector<char>::iterator position; //Line 7
//find
position = find(charlist.begin(), //Line 8
charlist.end(), 'd'); //Line 8
if (position != charlist.end()) //Line 9
cout << "Line 10: The element is found at " //Line 9
<< "position " //Line 10
<< (position - charlist.begin()) //Line 10
<< endl; //Line 10
else //Line 11
cout << "Line 12: The element is not in " //Line 12
<< "the list." << endl; //Line 12
//find_if
position = find_if(charlist.begin(), //Line 13
charlist.end(), isupper); //Line 13
if (position != charlist.end()) //Line 14
cout << "Line 15: The first uppercase " //Line 15
<< "letter is found at position " //Line 15
<< (position - charlist.begin()) //Line 15
<< endl; //Line 15
else //Line 16
cout << "Line 17: The element is not in " //Line 17
<< "the list." << endl; //Line 17
return 0;
}
```

### 示例运行

- 第 4 行：字符列表：a i C d e f o H u j
- 第 10 行：在位置 3 找到该元素
- 第 15 行：在位置 2 找到第一个大写字母

第 1 行的语句创建并初始化一个包含 10 个分量的字符数组 clist。第 2 行的语句创建向量容器 charlist，并使用字符数组 clist 对其进行初始化。第 3 行的语句创建一个 ostream 迭代器。第 5 行的语句输出 charlist。（在输出中，标记为第 4 行的行包含程序中第 4 行至第 6 行的输出。）第 7 行的语句声明类型为 vector<char>::iterator 的迭代器 position。第 8 行的语句在 charlist 中搜索 'd' 的第一次出现，并返回一个迭代器，该迭代器存储在 position 中。第 9 行至第 12 行的语句输出搜索结果。因为 'd' 是 charlist 中的第四个字符，所以其位置为 3。（在输出中，参见标记为第 10 行的行。）第 13 行的语句使用函数 find_if 在 charlist 中查找第一个大写字符。请注意，头文件 cctype 中的函数 isupper 作为第三个参数传递给函数 find_if（参见第 13 行）。第 14 行至第 17 行的语句输出搜索结果。charlist 中的第一个大写字符是 'C'，它是 charlist 的第三个元素；其位置为 2。（在输出中，参见标记为第 15 行的行。）

接下来，我们描述函数 find_end 和 find_first_of。这两个函数都有两种形式。函数 find_end 的原型如下：

```
template <class forwardIt1, class forwardIt2>
forwardIt1 find_end(forwardIt1 first1, forwardIt2 first2, forwardIt1 last1, forwardIt2 last2);
```

```
template <class forwardIt1, class forwardIt2, class BinaryPredicate>
forwardIt1 find_end(forwardIt1 first1, forwardIt2 first2, forwardIt1 last1, forwardIt2 last2,
BinaryPredicate op);
```

函数 find_end 的两种形式都在范围 first1...last1-1 中搜索作为范围 first2...last2-1 的子范围的最后一次出现。如果搜索成功，则函数返回在 first1...last1-1 中发生匹配的位置；否则，返回 last1。也就是说，函数 find_end 返回范围 first1...last1-1 中最后一个元素的位置，在该位置处，范围 first2...last2-1 是 first1...last1-1 的子范围。在第一种形式中，元素按相等性进行比较；在第二种形式中，比较 op(elementFirstRange, elementSecondRange) 必须为 true。

函数 find_first_of 的原型如下：

```
template <class forwardIt1, class forwardIt2>
forwardIt1 find_first_of(forwardIt1 first1, forwardIt2 first2, forwardIt1 last1, forwardIt2 last2);
```

```
template <class forwardIt1, class forwardIt2, class BinaryPredicate>
forwardIt1 find_first_of(forwardIt1 first1, forwardIt2 first2, forwardIt1 last1, forwardIt2 last2,
BinaryPredicate op);
```

第一种形式返回在范围 first1...last1-1 中，同时也在范围 first1...last1-1 中的范围 first2...last2-1 的第一个元素的位置。第二种形式返回在范围 first1...last1-1 中，对于范围 first2...last2-1 的第一个元素使 op(elemFirstRange, elemRange2) 为 true 的位置。如果未找到匹配项，两种形式都返回 last1-1。

示例 21-18 中的程序说明了如何使用函数 find_end 和 find_first_of。

