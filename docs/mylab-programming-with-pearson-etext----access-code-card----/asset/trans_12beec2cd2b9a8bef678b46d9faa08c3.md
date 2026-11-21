

```cpp
15
16 cout << "Original string:\n" << string1 << endl << endl;
17
18 // remove all characters from (and including) location 62
19 // through the end of string1
20 string1.erase( 62 );
21
22 // output new string
23 cout << "Original string after erase:\n" << string1
24 << "\n\nAfter first replacement:\n";
25
26 size_t position = string1.find( " " ); // find first space
27
28 // replace all spaces with period
29 while ( position != string::npos )
30 {
31 string1.replace( position, 1, "." );
32 position = string1.find( " ", position + 1 );
33 } // end while
34
35 cout << string1 << "\nAfter second replacement:\n";
36
37 position = string1.find( "." ); // find first period
38
39 // replace all periods with two semicolons
40 // NOTE: this will overwrite characters
41 while ( position != string::npos )
42 {
43 string1.replace( position, 2, "xxxx;;yyyy", 5, 2 );
44 position = string1.find( ".", position + 1 );
45 } // end while
46
47 cout << string1 << endl;
48 } // end main
```

原始字符串：
The values in any left subtree
are less than the value in the
parent node and the values in
any right subtree are greater
than the value in the parent node

原始字符串（擦除后）：
The values in any left subtree
are less than the value in the

第一次替换后：
The.values.in.any.left.subtree
are.less.than.the.value.in.the

第二次替换后：
The;;values;;in;;any;;left;;subtree
are;;less;;than;;the;;value;;in;;the

图 21.7 演示字符串成员函数 erase 和 replace。（第 2 部分，共 2 部分。）

第 26–33 行使用 find 定位每个空格字符的出现位置。随后通过调用字符串成员函数 replace 将每个空格替换为句号。函数 replace 接受三个参数：替换操作开始的字符串中字符的位置、要替换的字符数以及替换字符串。当未找到搜索字符时，成员函数 find 返回 string::npos。在第 32 行，向 position 加 1 以便从下一个字符的位置继续搜索。

第 37–45 行使用函数 find 查找每个句号，并使用另一个重载的函数 replace 将每个句号及其后的字符替换为两个分号。传递给此版本 replace 的参数包括：替换操作开始的元素位置、要替换的字符数、用作替换字符的替换字符串（从中选取子串）、字符串中替换子串开始的元素位置以及要使用的替换字符串中的字符数。

## 21.9 向字符串插入字符

类 string 提供用于向字符串插入字符的成员函数。图 21.8 演示了字符串插入功能。

该程序声明、初始化并输出字符串 string1、string2、string3 和 string4。第 19 行使用字符串成员函数 insert 将 string2 的内容插入到 string1 的第 10 个元素之前。

第 22 行使用 insert 将 string4 插入到 string3 的第 3 个元素之前。最后两个参数指定应插入的 string4 的起始元素和最后一个元素。使用 string::npos 会插入整个字符串。

```cpp
// Fig. 21.8: Fig21_08.cpp
// Demonstrating class string insert member functions.
#include <iostream>
#include <string>
using namespace std;

int main()
{
   string string1( "beginning end" );
   string string2( "middle " );
   string string3( "123456789" );
   string string4( "xx" );

   cout << "Initial strings:\nstring1: " << string1
      << "\nstring2: " << string2 << "\nstring3: " << string3
      << "\nstring4: " << string4 << "\n\n";

   // insert "middle" at location 10 in string1
   string1.insert( 10, string2 );

   // insert "xx" at location 3 in string3
   string3.insert( 3, string4, 0, string::npos );
}
```

图 21.8 | 演示类 string 的 insert 成员函数。（第 1 部分，共 2 部分。）

```cpp
24 cout << "Strings after insert:\nstring1: " << string1
25 << "\nstring2: " << string2 << "\nstring3: " << string3
26 << "\nstring4: " << string4 << endl;
27 } // end main
```

初始字符串：
string1: beginning end
string2: middle
string3: 123456789
string4: xx

插入后的字符串：
string1: beginning middle end
string2: middle
string3: 123x45678
string4: xx

图 21.8 | 演示类 string 的 insert 成员函数。（第 2 部分，共 2 部分。）

## 21.10 转换为基于指针的 char * 字符串

可以将 string 类对象转换为基于指针的字符串。如前所述，与基于指针的字符串不同，字符串不一定以空字符终止。当给定函数将基于指针的字符串作为参数时，这些转换函数非常有用。图 21.9 演示了将字符串转换为基于指针的字符串。

```cpp
1 // Fig. 21.9: Fig21_09.cpp
2 // Converting strings to pointer-based strings and character arrays.
3 #include <iostream>
4 #include <string>
5 using namespace std;
6
7 int main()
8 {
9 string string1( "STRINGS" ); // string constructor with char * arg
10 const char *ptr1 = nullptr; // initialize *ptr1
11 size_t length = string1.size(); //
12 char *ptr2 = new char[ length + 1 ]; // including null
13
14 // copy characters from string1 into allocated memory
15 string1.copy( ptr2, length, 0 ); // copy string1 to ptr2 char *
16 ptr2[ length ] = '\0'; // add null terminator
17
18 cout << "string1 is " << string1
19 << "\n\"string1 converted to a pointer-based string is "
20 << string1.c_str() << "\n\"ptr1 is \";"
21 // Assign to pointer ptr1 the const char * returned by
22 // function data(). NOTE: this is a potentially dangerous
```

图 21.9 | 将字符串转换为基于指针的字符串和字符数组。（第 1 部分，共 2 部分。）

```cpp
// assignment. If string1 is modified, pointer ptr1 can
// become invalid.
ptr1 = string1.data(); // non-null terminated char array

// output each character using pointer
for ( size_t i = 0; i < length; ++i )
   cout << *ptr1 + i; // use pointer arithmetic

cout << "\nptr2 is " << ptr2 << endl;
delete [] ptr2; // reclaim dynamically allocated memory
} // end main
```

string1 是 STRINGS
string1 转换为基于指针的字符串是 STRINGS
ptr1 是 STRINGS
ptr2 是 STRINGS

图 21.9 | 将字符串转换为基于指针的字符串和字符数组。（第 2 部分，共 2 部分。）

该程序声明一个 string、一个 size_t 和两个 char 指针（第 9–12 行）。字符串 string1 初始化为 "STRINGS"，ptr1 初始化为 nullptr，length 初始化为 string1 的长度。动态分配足够大小以容纳长度为 string1 的基于指针的字符串的等效内容的内存，并将其附加到 char 指针 ptr2。

第 15 行使用字符串成员函数 copy 将对象 string1 复制到 ptr2 指向的 char 数组中。第 16 行在 ptr2 指向的数组中放置终止空字符。

第 20 行使用函数 c_str 获取一个 const char *，它指向与 string1 具有相同内容的以空字符终止的基于指针的字符串。该指针被传递给流插入运算符以进行输出。

第 26 行将类 string 成员函数 data 返回的指针赋给 const char * ptr1。该成员函数返回一个非空字符终止的内置字符数组。本示例中我们不修改 string1。如果修改了 string1（例如，由于调用 string1.insert( 0, "abcd" ) 之类的成员函数导致字符串的动态内存地址发生变化），ptr1 可能会失效——这可能导致不可预测的结果。

第 29–30 行使用指针运算输出 ptr1 指向的字符数组。在第 32–33 行，输出基于指针的字符串 ptr2，并删除为 ptr2 分配的内存以避免内存泄漏。

> **常见编程错误 21.2** 未将 data 返回的字符数组以空字符终止可能导致运行时错误。

## 21.11 迭代器

类 string 提供迭代器（在第 15 章中介绍），用于字符串的正向和反向遍历。迭代器提供访问单个字符的语法，其语法类似于指针操作。迭代器不进行范围检查。图 21.10 演示了迭代器。

