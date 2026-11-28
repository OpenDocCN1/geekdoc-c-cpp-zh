

将逐字符复制并写入这些字符而不进行修改。如果文件作为文本处理，则不应设置该标志，因为需要对换行符进行特殊处理。例如，换行符仍然由两个字符组成。

某些实现提供了其他标志，例如 `nocreate`（打开时文件必须存在）和 `noreplace`（文件不得存在）。但是，这些标志不是标准的，因此不可移植。

可以使用运算符 `|` 组合标志。生成的 `openmode` 可以作为可选的第二个参数传递给构造函数。例如，以下语句以在末尾追加文本的方式打开文件：

```
std::ofstream file("xyz.out", std::ios::out|std::ios::app);
```

### 表 15.34. C++ 中打开模式的含义

| ios_base Flags | Meaning | C Mode |
| :--- | :--- | :--- |
| in | 读取（文件必须存在） | "r" |
| out | 清空并写入（如有必要则创建） | "w" |
| out|trunc | 清空并写入（如有必要则创建） | "w" |
| out|app | 追加（如有必要则创建） | "a" |
| app | 追加（如有必要则创建） | "a" |
| in|out | 读取和写入；初始位置为开头（文件必须存在） | "r+" |
| in|out|trunc | 清空、读取和写入（如有必要则创建） | "w+" |
| in|app | 在末尾更新（如有必要则创建） | "a+" |
| in|out|app | 在末尾更新（如有必要则创建） | "a+" |

无论文件是以读取和/或写入方式打开，都与相应流对象的类无关。如果未使用第二个参数，类仅确定默认打开模式。这意味着仅由类 `ifstream` 或类 `ofstream` 使用的文件可以以读取和写入方式打开。打开模式会传递给相应的流缓冲区类，由该类打开文件。但是，对象可执行的操作由流的类决定。

文件流拥有的文件也可以显式打开或关闭。为此定义了三个成员函数（表 15.35）。这些函数主要在未初始化即创建文件流时有用。

为了演示其用法，以下示例打开作为程序参数给出的所有文件名的文件并写入其内容（这对应于 UNIX 程序 `cat`）。

### 表 15.35. 用于打开和关闭文件的成员函数

| Member Function | Meaning |
|---|---|
| open(name) | 使用默认模式为流打开文件 |
| open(name, flags) | 使用 flags 作为模式为流打开文件 |
| close() | 关闭流的文件 |
| is_open() | 返回文件是否已打开 |

```
// io/cat1.cpp

// header files for file I/O
#include <fstream>
#include <iostream>
using namespace std;

// for all filenames passed as command-line arguments
// - open, print contents, and close file
int main (int argc, char* argv[])
{
    ifstream file;

    // for all command-line arguments
    for (int i=1; i<argc; ++i) {

        // open file
        file.open(argv[i]);

        // write file contents to cout
        char c;
        while (file.get(c)) {
            cout.put(c);
        }

        // clear eofbit and failbit set due to end-of-file
        file.clear();

        // close file
        file.close();
    }
}
```

请注意，在处理完文件后，必须调用 clear() 以清除在文件末尾设置的状态标志。之所以需要这样做，是因为流对象用于多个文件。请注意，open() 永远不会清除任何状态标志。因此，如果流在关闭并重新打开后不处于良好状态，您仍然需要调用 clear() 才能进入良好状态。如果打开不同的文件，情况也是如此。

与逐字符处理不同，您还可以通过将文件流缓冲区的指针作为参数传递给运算符 <<，在一条语句中打印文件的全部内容：

```
// write file contents to cout
std::cout << file.rdbuf();
```

详情请参见第 15.14.3 节，第 846 页。

## 15.9.4 随机访问

### 表 15.36. 流位置的成员函数

| Class | Member Function | Meaning |
| :--- | :--- | :--- |
| basic_istream<> | tellg() | 返回读取位置 |
| | seekg(pos) | 将读取位置设置为绝对值 |
| | seekg(offset,rpos) | 将读取位置设置为相对值 |
| basic_ostream<> | tellp() | 返回写入位置 |
| | seekp(pos) | 将写入位置设置为绝对值 |
| | seekp(offset,rpos) | 将写入位置设置为相对值 |

表 15.36 列出了为 C++ 流内定位定义的成员函数。这些函数区分读取位置和写入位置（g 代表 get，p 代表 put）。读取位置函数定义在 basic_istream<> 中，写入位置函数定义在 basic_ostream<> 中。但是，并非所有流类都支持定位。例如，未定义对流 cin、cout 和 cerr 进行定位。文件的定位定义在基类中，因为通常会传递 istream 和 ostream 类型的引用。

函数 seekg() 和 seekp() 可以使用绝对位置或相对位置调用。要处理绝对位置，必须使用 tellg() 和 tellp()，它们将绝对位置作为 pos_type 类型的值返回。该值不是整数值，也不仅仅是字符作为索引的位置，因为逻辑位置和实际位置可能不同。例如，在 Windows 文本文件中，换行符在文件中由两个字符表示，尽管在逻辑上它只是一个字符。如果文件对字符使用某种多字节表示，情况会更糟。

pos_type 的精确定义有些复杂：C++ 标准库定义了一个用于文件位置的全局类模板 fpos<>。类 fpos<> 用于为 char 和 wchar_t 流定义类型 streampos 和 wstreampos。这些类型用于定义相应字符特性的 pos_type（参见第 16.1.4 节，第 855 页），而特性的这个 pos_type 成员用于定义相应流类的 pos_type。因此，您也可以使用 streampos 作为流位置的类型。但是，使用 long 或 unsigned long 是错误的，因为 streampos 不再是整数类型。4 以前，streampos 用于流位置，并且它简单地定义为 unsigned long。

```
// save current file position
std::ios::pos_type pos = file.tellg();
// ...
// seek to file position saved in pos
file.seekg(pos);
```

与

```
std::ios::pos_type pos;
```

相比，您也可以写：

```
std::streampos pos;
```

对于相对值，偏移量可以相对于三个位置，为这些位置定义了相应的常量（表 15.37）。这些常量定义在类 ios_base 中，类型为 seekdir。

| Constant | Meaning |
| :--- | :--- |
| beg | 位置相对于开头（“开头”） |
| cur | 位置相对于当前位置（“当前”） |
| end | 位置相对于结尾（“结尾”） |

偏移量的类型是 off_type，它是 streamoff 的间接定义。与 pos_type 类似，streamoff 用于定义特性的 off_type（参见第 16.1.4 节，第 855 页）和流类。但是，streamoff 是有符号整数类型，因此可以使用整数值作为流偏移量。例如：

```
// seek to the beginning of the file
file.seekg (0, std::ios::beg);
// ...
// seek 20 characters forward
file.seekg (20, std::ios::cur);
// ...
// seek 10 characters before the end
file.seekg (-10, std::ios::end);
```

在所有情况下，都必须小心仅在文件内进行定位。如果位置位于文件开头之前或文件末尾之后，则行为未定义。

以下示例演示了 seekg() 的用法。它使用一个函数，该函数将文件内容写入两次：

```
// io/cat2.cpp
// header files for file I/O
#include <iostream>
#include <fstream>

