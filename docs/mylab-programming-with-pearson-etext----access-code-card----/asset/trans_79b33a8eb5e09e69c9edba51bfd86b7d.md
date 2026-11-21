

### 良好编程实践 13.1

将 `bool` 值显示为 `true` 或 `false`，而非分别为非零或 `0`，可使程序输出更清晰。

```cpp
// Fig. 13.20: fig13_20.cpp
// Stream manipulators boolalpha and noboolalpha.
#include <iostream>
using namespace std;

int main()
{
   bool booleanValue = true;

   // display default true booleanValue
   cout << "booleanValue is " << booleanValue << endl;

   // display booleanValue after using boolalpha
   cout << "booleanValue (after using boolalpha) is "
      << boolalpha << booleanValue << endl << endl;

   cout << "switch booleanValue and use noboolalpha" << endl;
   booleanValue = false; // change booleanValue
   cout << noboolalpha << endl; // use noboolalpha

   // display default false booleanValue after using noboolalpha
   cout << "booleanValue is " << booleanValue << endl;

   // display booleanValue after using boolalpha again
   cout << "booleanValue (after using boolalpha) is "
      << boolalpha << booleanValue << endl;
} // end main
```

```
booleanValue is 1
booleanValue (after using boolalpha) is true
switch booleanValue and use noboolalpha
booleanValue is 0
booleanValue (after using boolalpha) is false
```

### 图 13.20 | 流操纵符 boolalpha 和 noboolalpha.

## 13.7.8 通过成员函数 flags 设置和重置格式状态

在 13.7 节中，我们一直使用流操纵符来更改输出格式特性。我们现在讨论如何在应用多个操纵后，将输出流的格式返回到其默认状态。不带参数的成员函数 flags 以 fmtflags 数据类型（ios_base 类的一种）返回当前格式设置，该类型表示格式状态。带有 fmtflags 参数的成员函数 flags 按参数指定的方式设置格式状态，并返回先前的设置。flags 返回的值的初始设置在不同系统上可能有所不同。图 13.21 的程序使用成员函数 flags 保存流的原始格式状态（第 17 行），然后恢复原始格式设置（第 25 行）。

```cpp
// Fig. 13.21: fig13_21.cpp
// Flags member function.
#include <iostream>
using namespace std;

int main()
{
   int integerValue = 1000;
   double doubleValue = 0.0947628;

   // display flags value, int and double values (original format)
   cout << "The value of the flags variable is: " << cout.flags()
      << "\nPrint int and double in original format:\n"
      << integerValue << " 't' " << doubleValue << endl << endl;

   // use cout flags function to save original format
   ios_base::fmtflags originalFormat = cout.flags();
   cout << showbase << oct << scientific; // change format

   // display flags value, int and double values (new format)
   cout << "The value of the flags variable is: " << cout.flags()
      << "\n\nPrint int and double in a new format:\n"
      << integerValue << " 't' " << doubleValue << endl << endl;

   cout.flags( originalFormat ); // restore format

   // display flags value, int and double values (original format)
   cout << "The restored value of the flags variable is: "
      << cout.flags()
      << "\n\nPrint values in original format again:\n"
      << integerValue << " 't' " << doubleValue << endl;
} // end main
```

```
The value of the flags variable is: 513
Print int and double in original format:
1000 't' 0.0947628

The value of the flags variable is: 012011
Print int and double in a new format:
01750 't' 9.476280e-002

The restored value of the flags variable is: 513
Print values in original format again:
1000 't' 0.0947628
```

### 图 13.21 | flags 成员函数.

## 13.8 流错误状态

可通过 ios_base 类中的位来测试流的状态。本书前面曾说明，例如，可以测试输入是否成功。图 13.22 展示了如何测试这些位。在工业级代码中，你会希望对 I/O 操作执行类似的测试。

```cpp
// Fig. 13.22: fig13_22.cpp
// Testing error states.
//#include <iostream>
using namespace std;

int main()
{
   int integerValue;

   // display results of cin functions
   cout << "Before a bad input operation:"
      << "\n\ncin.rdstate(): " << cin.rdstate()
      << "\n cin.eof(): " << cin.eof()
      << "\n cin.fail(): " << cin.fail()
      << "\n cin.bad(): " << cin.bad()
      << "\n cin.good(): " << cin.good()
      << "\n\nExpects an integer, but enter a character: ";

   cin >> integerValue; // enter character value
   cout << endl;

   // display results of cin functions after bad input
   cout << "After a bad input operation:"
      << "\n\ncin.rdstate(): " << cin.rdstate()
      << "\n cin.eof(): " << cin.eof()
      << "\n cin.fail(): " << cin.fail()
      << "\n cin.bad(): " << cin.bad()
      << "\n cin.good(): " << cin.good() << endl << endl;

   cin.clear(); // clear stream

   // display results of cin functions after clearing cin
   cout << "After cin.clear(): " << "\ncin.fail(): " << cin.fail()
      << "\ncin.good(): " << cin.good() << endl;

   // end main
}
```

```
Before a bad input operation:
cin.rdstate(): 0
cin.eof(): 0
cin.fail(): 0
cin.bad(): 0
cin.good(): 1

Expects an integer, but enter a character: A

After a bad input operation:
cin.rdstate(): 2
cin.eof(): 0
cin.fail(): 1
cin.bad(): 0
cin.good(): 0
After cin.clear():
cin.fail(): 0
cin.good(): 1
```

### 图 13.22 | 测试错误状态.

遇到文件结束符后，输入流的 eofbit 将被置位。程序可以使用成员函数 eof 来确定在尝试从流中提取超过流末尾的数据后，是否已遇到文件结束符。调用

```
cin.eof()
```

如果在 cin 上已遇到文件结束符，则返回 true，否则返回 false。

当流上发生格式错误且未输入任何字符时，流的 failbit 将被置位（例如，当你尝试读取一个数字而用户输入一个字符串时）。发生此类错误时，字符不会丢失。fail 成员函数报告流操作是否失败。通常，可以从此类错误中恢复。

当发生导致数据丢失的错误时，流的 badbit 将被置位。bad 成员函数报告流操作是否失败。通常，此类严重故障不可恢复。

如果流上未设置 eofbit、failbit 或 badbit 中的任何一位，则流的 goodbit 将被置位。

如果 bad、fail 和 eof 函数都将返回 false，则 good 成员函数返回 true。I/O 操作应仅在“良好”流上进行。

rdstate 成员函数返回流的错误状态。例如，调用 cout.rdstate 将返回流的状态，然后可以通过检查 eofbit、badbit、failbit 和 goodbit 的 switch 语句对其进行测试。测试流状态的首选方法是使用成员函数 eof、bad、fail 和 good——使用这些函数无需熟悉特定状态位。

clear 成员函数用于将流的状态恢复为“良好”，以便可以在该流上继续进行 I/O 操作。clear 的默认参数是 goodbit，因此语句

```
cin.clear();
```

将清除 cin 并为流设置 goodbit。语句

```
cin.clear( ios::failbit )
```

将设置 failbit。当对 cin 执行用户定义类型的输入并遇到问题时，你可能希望这样做。clear 这个名称在此语境下可能看起来不合适，但它是正确的。

图 13.22 的程序演示了成员函数 rdstate、eof、fail、bad、good 和 clear。实际输出的值在不同编译器上可能有所不同。

basic_ios 的 operator! 成员函数在设置了 badbit、failbit 或两者时返回 true。operator void * 成员函数在设置了 badbit、failbit 或两者时返回 false (0)。在选择语句或重复语句的控制下测试 true/false 条件时，这些函数在文件处理中很有用。

