

s1 == s2 // 如果 s1 和 s2 包含相同的字符，则返回 true
s1 < "hello" // 返回 s1 是否小于 C 字符串 "hello"

如果使用 <、<=、> 或 >= 比较字符串，则其字符将根据当前字符特性按字典顺序进行比较。例如，以下所有比较都会产生 true：

```
std::string("aaaa") < std::string("bbbb")
std::string("aaaa") < std::string("abba")
std::string("aaaa") < std::string("aaaaa")
```

通过使用 compare() 成员函数，可以比较子字符串。compare() 成员函数可以为每个字符串处理多个参数，因此可以通过索引和长度指定子字符串。请注意，compare() 返回整数值而非布尔值。此返回值的含义如下：0 表示相等，小于 0 的值表示较小，大于 0 的值表示较大。例如：

```
std::string s("abcd");
s.compare("abcd") // returns 0
s.compare("dcba") // returns a value < 0 (s is less)
s.compare("ab") // returns a value > 0 (s is greater)
s.compare(s) // returns 0 (s is equal to s)
s.compare(0,2,s,2,2) // returns a value < 0 ("ab" is less than "cd")
s.compare(1,2,"cx",2) // returns 0 ("bc" is equal to "bc")
```

要使用不同的比较标准，可以定义自己的比较标准并使用 STL 字符算法（示例请参见第 13.2.14 节，第 684 页），或者可以使用特殊的字符特性，使其以不区分大小写的方式进行比较。但是，由于带有特殊特性类的字符串类型是不同的数据类型，因此无法将这些字符串与 string 类型的对象进行组合或处理。示例请参见第 13.2.15 节，第 689 页。

在面向国际市场的程序中，可能需要根据特定语言环境比较字符串。locale 类提供了谓词运算符，以便以这种方式进行比较（详情请参见第 16.3 节，第 688 页）。它使用字符串排序方面，该方面用于根据某些语言环境惯例比较字符串以进行排序。详情请参见第 16.4.5 节，第 904 页。

## 13.2.8 修改器

可以使用不同的成员函数和运算符来修改字符串。

### 赋值

要修改字符串，可以使用 operator = 赋予新值。赋值可以是字符串、C 字符串或单个字符。此外，当需要多个参数来描述新值时，可以使用 assign() 成员函数来赋值字符串。例如：

```
const std::string aString("othello");
std::string s;
s = aString; // assign "othello"
s = "two\nlines"; // assign a C-string
s = ';'; // assign a single character

s.assign(aString); // assign "othello" (equivalent to operator =)
s.assign(aString, 1, 3); // assign "the"
s.assign(aString, 2, std::string::npos); // assign "hello"

s.assign("two\nlines"); // assign a C-string (equivalent to operator =)
s.assign("nico", 5); // assign the character array: 'n' 'i' 'c' 'o' '\0'
s.assign(5, 'x'); // assign five characters: 'x' 'x' 'x' 'x' 'x'
```

还可以分配由两个迭代器定义的字符范围。详情请参见第 13.2.14 节，第 684 页。

### 交换值

与许多非平凡类型一样，string 类型提供了 swap() 函数的特化版本，用于交换两个字符串的内容（全局 swap() 函数在第 5.5.2 节，第 136 页中介绍过）。针对字符串的 swap() 特化版本保证了常数复杂度，因此如果在赋值后不需要被赋值的字符串，则应使用它来交换字符串的值并赋值字符串。

### 清空字符串

要删除字符串中的所有字符，有多种方法。例如：

```
std::string s;
s = ""; // assign the empty string
s.clear(); // clear contents
s.erase(); // erase all characters
```

### 插入和删除字符

有许多成员函数可用于插入、删除、替换和擦除字符串中的字符。要追加字符，可以使用 operator +=、append() 和 push_back()。例如：

```
const std::string aString("othello");
std::string s;
s += aString; // append "othello"
s += "two\nlines"; // append C-string
s += '\n'; // append single character
s += { 'o', 'k' }; // append an initializer list of characters (since C++11)
s.append(aString); // append "othello" (equivalent to operator +=)
s.append(aString, 1, 3); // append "the"
s.append(aString, std::string::npos); // append "hello"

s.append("two\nlines"); // append C-string (equivalent to operator +=)
s.append("nico", 5); // append character array: 'n' 'i' 'c' 'o' '\0'
s.append(5, 'x'); // append five characters: 'x' 'x' 'x' 'x' 'x'

s.push_back('\n'); // append single character (equivalent to operator +=)
```

operator += 追加单参数值，包括自 C++11 以来的字符初始化列表。append() 针对不同参数进行了重载。append() 的一个版本允许你追加由两个迭代器指定的字符范围（请参见第 13.2.1.4 节，第 684 页）。push_back() 成员函数用于后插迭代器，以便 STL 算法能够将字符追加到字符串（有关后插迭代器的详细信息请参见第 9.4.2 节，第 455 页；有关其与字符串一起使用的示例请参见第 13.2.1.4 节，第 688 页）。

与 append() 类似，多个 insert() 成员函数允许你插入字符。这些函数需要字符的索引，新字符将在该字符之后插入：

```
const std::string aString("age");
std::string s("pp");

s.insert(1, aString); // s: page
s.insert(1, "ersifl"); // s: perisflage
```

请注意，没有提供传递索引和单个字符的 insert() 成员函数。因此，必须传递字符串或附加数字：

```
s.insert(0, ' '); // ERROR
s.insert(0, " "); // OK
```

你也可以尝试

```
s.insert(0, 1, ' '); // ERROR: ambiguous
```

然而，这会导致一个令人讨厌的歧义，因为 insert() 针对以下签名进行了重载：

```
insert (size_type idx, size_type num, charT c); // position is index
insert (iterator pos, size_type num, charT c); // position is iterator
```

对于 string 类型，size_type 通常定义为 unsigned，而 iterator 通常定义为 char*。在这种情况下，第一个参数 0 有两个等效转换。因此，要获得正确的行为，必须编写：

```
s.insert((std::string::size_type)0, 1, ' '); // OK
```

此处描述的歧义的第二种解释是使用迭代器插入字符的示例。如果希望将插入位置指定为迭代器，可以通过三种方式实现：插入单个字符、插入特定数量的相同字符，以及插入由两个迭代器指定的字符范围（请参见第 13.2.1.4 节，第 684 页）。

与 append() 和 insert() 类似，多个 erase() 函数和 pop_back()（自 C++11 起）用于删除字符，多个 replace() 函数用于替换字符。例如：

```
std::string s = "i18n"; // s: i18n
s.replace(1,2,"nternationalizatio"); // s: internationalization
s.erase(13); // s: international
s.erase(7,5); // s: internal
s.pop_back(); // s: interna (since C++11)
s.replace(0,2,"ex"); // s: externa
```

可以使用 resize() 更改字符数量。如果作为参数传递的新大小小于当前字符数量，则将从末尾删除字符。如果新大小大于当前字符数量，则将在末尾追加字符。可以传递在字符串大小增长时要追加的字符。如果不传递，则使用字符类型的默认构造函数（对于 char 类型，这是 '\0' 字符）。

## 13.2.9 子字符串和字符串连接

可以使用 substr() 成员函数从任何字符串中提取子字符串。例如：

```
std::string s("interchangeability");
s.substr() // returns a copy of s
s.substr(11) // returns string("ability")
s.substr(5,6) // returns string("change")
s.substr(s.find('c')) // returns string("changeability")
```

可以使用 operator+ 连接两个字符串或 C 字符串，或者将其中之一与单个字符连接。例如，以下语句

```
std::string s1("enter");
std::string s2("nation");
std::string i18n;
i18n = 'i' + s1.substr(1) + s2 + "aliz" + s2.substr(1);
std::cout << "i18n means: " + i18n << std::endl;
```

产生以下输出：

```
i18n means: internationalization
```

自 C++11 起，operator + 也针对作为右值引用的字符串进行了重载，以支持移动语义。因此，如果传递给 operator + 的字符串参数之后不再需要，则应使用 move() 将其传递给运算符。例如：

```
std::string foo()
{
    std::string s1("international");
    std::string s2("ization");

