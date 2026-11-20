

```cpp
struct books book2;
// Declare Book2 of type Book
// specification of book 1
strcpy( book1.title, "C++ Programming");
strcpy( book1.author, "Chandi ");
strcpy( book1.subject, "C++ ");
book1.book_id = 64407;
// book 2 specification
strcpy( book2.title, "Billi");
strcpy( book2.author, "hakita");
strcpy( book2.subject, "Tele");
book2.book_id = 64700;
// Print
cout << "Booktitle : " << book1.title <<endl;
cout << "Bookauthor : " << book1.author <<endl;
cout << "Booksubject : " << book1.subject <<endl;
cout << "Bookid : " << book1.book_id <<endl;
// Print
cout << "Booktitle : " << book2.title <<endl;
cout << "Bookauthor : " << book2.author <<endl;
cout << "Booksubject : " << book2.subject <<endl;
cout << "Bookid : " << book2.book_id <<endl;
return 0;
}
```

输出：
```
Booktitle : C++ Programming
Bookauthor : Chandi
Booksubject : C++
Bookid : 64407
Booktitle : Billi
Bookauthor : hakita
Booksubject : Tele
Bookid : 64700
```

## 作为函数参数的结构体

结构体可以像任何其他变量或指针一样作为函数参数传递。结构体变量的访问方式与前一示例中的变量相同：

```cpp
#include <iostream>
#include <cstring>

using namespace std;

void printbook ( struct books book );

struct books {
   char  title[70];
   char  author[60];
   char  subject[90];
   int   book_id;
};

int main() {
   struct books book1;      // Declare Book1 of type Book
   struct books book2;      // Declare Book2 of type Book

   // specification of book 1
   strcpy( book1.title, "C++ Programming");
   strcpy( book1.author, "Chandi ");
   strcpy( book1.subject, "C++ ");
   book1.book_id = 64407;

   // book 2 specification
   strcpy( book2.title, "Billi");
   strcpy( book2.author, "hakita");
   strcpy( book2.subject, "Tele");
   book2.book_id = 64700;

   // Print book1 info
   printbook( book1 );
   // Print book2 info
   printbook( book2 );
   return 0;
}

void printbook( struct books book ) {
   cout << "Booktitle : "<< book.title <<endl;
   cout << "Bookauthor : "<< book.author <<endl;
   cout << "Booksubject : "<< book.subject <<endl;
   cout << "Bookid : "<< book.book_id <<endl;
}
```

输出：
```
Booktitle : C++ Programming
Bookauthor : Chandi
Booksubject : C++
Bookid : 64407
Booktitle : Billi
Bookauthor : hakita
Booksubject : Tele
Bookid : 64700
```

本章介绍 C++ 语法的基础知识，以及如何编译和运行程序。我们将学习 C++ 的基本术语，如分号、块、关键字和注释。我们还将了解各种数据类型和变量，并通过多个示例说明类型。此外，还将介绍常量和修饰符及其多种类型、存储类、运算符以及各种循环和决策语句。

我们还涉及了 C++ 中什么是函数以及如何声明函数等主题。什么是参数，什么是数字、数组、字符串和指针？最后，通过各种术语和示例，我们学习如何在 C++ 中处理文件。

![](img/6312487c8ce3fb913104d4340b9e93e8_142_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## 使用数字和空格

### 本章内容

- 在数值类型和字符串类型之间转换
- 数值类型的限制和其他属性
- 创建熟化和原始用户定义字面量
- 构建字符串辅助库
- 使用 std::format 格式化文本

在上一章中，我们学习了 C++ 语法的基础知识以及如何构建和运行程序，这些内容在前一章中已介绍。什么是基本的 C++ 词汇，如分号、块、关键字和注释？我们还学习了不同类型的数据和变量，以及如何利用各种示例来演示它们。什么是常量和修饰符，以及存储类、运算符和各种循环与决策语句的形式？什么是 C++ 函数，如何声明一个函数？参数与数字、数组、字符串和指针之间有什么区别？最后，我们学习了如何使用各种术语和示例在 C++ 中处理文件。

**在本章中，我们将重点介绍使用不同的数字类型和字符串。**

## 将数值类型转换为字符串类型

在创建 C++ 程序时，通常需要将字符串转换为整数和双精度浮点数等数字。本节讨论可将字符串转换为 int 和 double 值以及将数值转换为字符串的函数。使用 C++ 创建程序时，必须将数据从一种类型转换为另一种类型。数据转换应确保在将现有数据转换为新类型时不会丢失数据。在将文本数据转换为整数以及反之亦然时，这一点尤其重要。

## 将字符串转换为数字

- 方法 1：使用 stringstream 或 sscanf 类。
- 方法 2：使用 stoi() 或 atoi 转换字符串。
- 这两种技术已被深入探讨。
- Boost lexical cast 是第三种方法。

Boost 库有一个名为 lexical cast("string") 的内置函数，可将字符串转换为数字。如果输入无效，它会抛出 "bad lexical cast" 异常。

使用 stoi 和 atoi，std::string 类提供了多种方法，用于将字符串转换为整数、长整型、双精度浮点数、浮点数及其他类型。std:: 支持以下转换函数。下表列出了这些字符串函数：

| 函数 | 描述 |
| :--- | :--- |
| stoi | 使用此方法将字符串转换为整数。 |
| stol | |
| stoll | |
| atoi | 使用此方法将字节字符串转换为整数。 |
| atol | |
| atoll | |
| stof | 将字节转换为浮点值。 |
| stod | |
| stold | |
| stoul | 使用此方法将字节字符串转换为无符号整数。 |
| stoull | |

### 示例：

```cpp
//C++ code to demonstrate working of
lexical_cast()

#include<iostream>
#include <boost/lexical_cast.hpp>
#include <string> // for string
using namespace std;
int main()
{
string str = "4";
string str1 = "4.5";

// Initializing f_value with casted float
// f_value is 4.5
float f_value = boost::lexical_cast<float>(str1);

// Initializing i_value with casted int
// i_value is 5
int i_value = boost::lexical_cast<int>(str);

//Displaying casted values
cout << "The float value after casting : ";
cout << f_value <<endl;
cout << "The int value after casting : ";
cout << i_value <<endl;

return 0;
}
```

转换后的浮点值：4.5
转换后的整数值：4

## 将数字转换为字符串

### 第一种方法是使用字符串流

字符串流在此函数中定义一个流对象，将名称作为流写入该对象，然后在内部使用 “str()” 将数字转换为字符串。

### 示例：

```cpp
// C++ code to demonstrate string
// stream method
// to convert number to string.
#include<iostream>
#include <sstream> // for string streams
#include <string> // for string
using namespace std;
int main()
{
    int num = 2020;

    // declaring output string stream
    ostringstream str1;

    // Sending a number as a stream
    // string
    str1 << num;

    // the str() converts number into
    // string
    string geek = str1.str();

    // Displaying the string
    cout << "Newly formed string from number is : ";
    cout << geek<< endl;

    return 0;
}
```

从数字生成的新字符串：2020

### 第二种方法是 to_string() 函数

此方法接受一个数字（任何数据类型），并将其作为字符串返回。

### 示例：

```cpp
// C++ code to demonstrate "to_string()"
// method
// to convert number to string.
#include<iostream>
#include<string> // for string and to_string()
using namespace std;
int main()
{
    // Declaring integer
    int i_val = 10;

    // Declaring float
    float f_val = 20.50;

    // Conversion of int into string
    // to_string()
    string stri = to_string(i_val);

    // Conversion of float into string
    // to_string()
    string strf = to_string(f_val);

    // Displaying the converted strings
    cout << "The integer in string: ";
    cout << stri << endl;
    cout << "The float in string: ";
    cout << strf << endl;

    return 0;
}
```

