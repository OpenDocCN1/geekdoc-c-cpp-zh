

原始字符串字面量使得处理数据库查询字符串、正则表达式、文件路径等变得更加容易。正则表达式在第19章中讨论。

## C++ std::string 类

C++作为标准库的一部分，提供了对字符串概念的大幅改进的实现。在C++中，std::string是一个类（实际上是basic_string类模板的一个实例化），它支持与<string>函数许多相同的功能，但会为你处理内存分配。string类定义在std命名空间的<string>头文件中，并在前一章中已经介绍过。现在是时候更深入地了解它了。

### C风格字符串有什么问题？

为了理解C++ string类的必要性，请考虑C风格字符串的优缺点。

- **优点：**
  - 它们很简单，利用底层基本字符类型和数组结构。
  - 它们很轻量，如果使用得当，只占用所需的内存。
  - 它们是低级的，因此你可以轻松地将它们作为原始内存进行操作和复制。
  - C程序员很了解它们——为什么要学习新东西？

- **缺点：**
  - 它们需要付出惊人的努力来模拟一流的字符串数据类型。
  - 它们不容错，容易出现难以查找的内存错误。
  - 它们没有利用C++的面向对象特性。
  - 它们要求程序员了解其底层表示。

前面的列表经过精心构建，旨在让你认为也许存在更好的方法。正如你将学到的，C++字符串解决了C字符串的所有问题，并使关于C字符串相对于一流数据类型的优势的大多数论点变得无关紧要。

### 使用string类

尽管string是一个类，但你几乎总是可以将其视为内置类型。事实上，你越是这样思考，效果越好。通过运算符重载的魔力，C++字符串比C风格字符串易用得多。例如，+运算符为字符串重新定义，表示“字符串连接”。以下代码生成1234：

```cpp
string A("12");
string B("34");
string C;
C = A + B; // C is "1234"
```

+=运算符也被重载，以便你可以轻松地追加字符串：

```cpp
string A("12");
string B("34");
A += B; // A is "1234"
```

C字符串的另一个问题是你不能使用==来比较它们。假设你有以下两个字符串：

```cpp
char a[] = "12";
char b[] = "12";
```

按以下方式编写比较总是返回false，因为它比较的是指针值，而不是字符串的内容：

```cpp
if (a == b)
```

请注意，C数组和指针是相关的。你可以将C数组（如示例中的b数组）视为指向数组第一个元素的指针。第7章更深入地探讨了数组-指针二元性。

要比较C字符串，你需要编写类似以下的内容：

```cpp
if (strcmp(a, b) == 0)
```

此外，无法使用<、< >、==或>来比较C字符串，因此strcmp()根据字符串的字典序关系返回-1、0或1。这会导致非常笨拙且难以阅读的代码，而且也容易出错。

使用C++字符串时，operator==、operator!=、operator<等都被重载以作用于实际的字符串字符。单个字符仍然可以通过operator[]访问。

如以下代码所示，当字符串操作需要扩展字符串时，内存要求会由string类自动处理，因此内存溢出已成为过去式：

```cpp
string myString = "hello";
myString += ", there";
string myOtherString = myString;
if (myString == myOtherString) {
    myOtherString[0] = 'H';
}
cout << myString << endl;
cout << myOtherString << endl;
```

```
hello, there
Hello, there
```

在这个示例中有几点需要注意。一点是，尽管在几个地方分配和调整了字符串大小，但没有内存泄漏。所有这些字符串对象都作为栈变量创建。虽然string类确实有大量的分配和调整大小工作要做，但当字符串对象超出作用域时，string析构函数会清理这些内存。

另一点需要注意的是，运算符的工作方式符合你的预期。例如，=运算符复制字符串，这很可能是你想要的。如果你习惯于使用基于数组的字符串，这对你来说要么是耳目一新的解放，要么有些令人困惑。别担心——一旦你学会信任string类能做正确的事情，生活就会轻松得多。

为了兼容性，你可以在字符串上使用c_str()方法来获取一个const字符指针，表示C风格字符串。但是，每当字符串需要执行任何内存重新分配，或者字符串对象被销毁时，返回的const指针就会失效。你应该在使用结果之前立即调用该方法，以便它准确反映字符串的当前内容，并且你绝不能从函数中返回在基于栈的字符串对象上调用c_str()的结果。

还有一个data()方法，在C++14之前，它始终像c_str()一样返回const char*。但是，从C++17开始，当在非const字符串上调用时，data()返回char*。

有关可对字符串对象执行的所有受支持操作的完整列表，请参阅标准库参考，参见附录B。

### std::string 字面量

源代码中的字符串字面量通常被解释为const char*。你可以使用标准用户定义字面量"s"来将字符串字面量解释为std::string。

```cpp
auto string1 = "Hello World"; // string1 is a const char*
auto string2 = "Hello World"s; // string2 is an std::string
```

标准用户定义字面量"s"需要using namespace std::string_literals;或using namespace std::literals;。

### 高级数值转换

std命名空间包含许多辅助函数，可轻松将数值转换为字符串，并将字符串转换为数值。以下函数可用于将数值转换为字符串。所有这些函数都会处理内存分配。它们会创建并返回一个新的字符串对象。

- string to_string(int val);
- string to_string(unsigned val);
- string to_string(long val);
- string to_string(unsigned long val);
- string to_string(long long val);
- string to_string(unsigned long long val);
- string to_string(float val);
- string to_string(double val);
- string to_string(long double val);

这些函数使用起来非常简单。例如，以下代码将long double值转换为字符串：

```cpp
long double d = 3.14L;
string s = to_string(d);
```

反向转换由以下一组函数完成，这些函数也定义在std命名空间中。在这些原型中，str是你想要转换的字符串，idx是接收第一个未转换字符索引的指针，base是转换过程中应使用的数学基数。idx指针可以是空指针，在这种情况下将被忽略。这些函数忽略前导空白，如果无法执行转换则抛出invalid_argument，如果转换后的值超出返回类型的范围则抛出out_of_range。

- int stoi(const string& str, size_t *idx=0, int base=10);
- long stol(const string& str, size_t *idx=0, int base=10);
- unsigned long stoul(const string& str, size_t *idx=0, int base=10);
- long long stoll(const string& str, size_t *idx=0, int base=10);
- unsigned long long stoull(const string& str, size_t *idx=0, int base=10);
- float stof(const string& str, size_t *idx=0);
- double stod(const string& str, size_t *idx=0);
- long double stold(const string& str, size_t *idx=0);

以下是一个示例：

```cpp
const string toParse = " 123USD";
size_t index = 0;
int value = stoi(toParse, &index);
cout << "Parsed value: " << value << endl;
cout << "First non-parsed character: '" << toParse[index] << "'" << endl;
```

```
Parsed value: 123
First non-parsed character: 'U'
```

### 低级数值转换

C++17标准还提供了一些较低级别的数值转换函数，全部定义在<charconv>头文件中。这些函数不执行任何内存分配，而是使用由调用者分配的缓冲区。此外，它们针对高性能进行了调优，并且与区域设置无关（有关本地化的详细信息，请参见第19章）。最终结果是，这些函数比其他高级数值转换函数快几个数量级。如果你需要高性能、与区域设置无关的转换，例如将数值数据序列化/反序列化为JSON、XML等人类可读格式，则应该使用这些函数。

