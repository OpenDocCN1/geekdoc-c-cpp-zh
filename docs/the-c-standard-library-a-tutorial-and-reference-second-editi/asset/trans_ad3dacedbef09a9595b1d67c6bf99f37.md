

- 类模板 `basic_iostream<>` 同时派生自 `basic_istream<>` 和 `basic_ostream<>`。该类模板定义了可用于读取和写入的对象。

- 类模板 `basic_streambuf<>` 是 IOStream 库的核心。该类定义了流可写入或读取的所有表示的接口，并被其他流类用于执行字符的读取和写入。为了访问某些外部表示，类派生自 `basic_streambuf<>`。有关详细信息，请参见以下小节。

## 流缓冲区类的用途

IOStream 库的设计采用了严格的职责分离。派生自 `basic_ios` 的类仅处理数据的*格式化*。² 字符的读取和写入由 `basic_ios` 子对象维护的流缓冲区执行。流缓冲区提供用于读取和写入的字符缓冲区。此外，流缓冲区形成了对外部表示（例如文件或字符串）的抽象。

因此，在使用新的外部表示（例如套接字或图形用户界面组件）进行 I/O、重定向流或将流组合成管道（例如，在写入另一个流之前压缩输出）时，流缓冲区发挥着重要作用。此外，当对同一外部表示进行同时 I/O 时，流缓冲区会同步 I/O。这些技术的详细信息在第 15.12 节（第 819 页）中解释。

通过使用流缓冲区，定义对新“外部表示”（例如新存储设备）的访问非常简单。所需做的就是从 `basic_streambuf<>` 或适当的特化派生一个新的流缓冲区类，并为该新外部表示定义读取和/或写入字符的函数。如果流对象初始化为使用新流缓冲区类的对象，则所有格式化 I/O 选项都会自动可用。有关流缓冲区的详细信息，请参见第 15.13 节（第 826 页）；有关如何为访问特殊存储设备定义新流缓冲区的示例，请参见第 15.13.3 节（第 832 页）。

## 详细类定义

与 IOStream 库中的所有类模板一样，类模板 `basic_ios<>` 由两个参数参数化，定义如下：

```cpp
namespace std {
    template <typename charT,
              typename traits = char_traits<charT> >
    class basic_ios;
}
```

模板参数是流类使用的字符类型以及描述流类使用的字符类型特征的类。

特征类中定义的特征示例包括用于表示文件结束³ 的值以及关于如何复制或移动字符序列的指令。通常，字符类型的特征与字符类型耦合，因此为特定字符类型定义专用化的类模板是合理的。因此，如果 `charT` 是字符类型参数，特征类默认为 `char_traits<charT>`。C++ 标准库为字符类型 `char`、`char16_t`、`char32_t` 和 `wchar_t` 提供了类 `char_traits` 的特化。⁴ 有关字符特征的更多详细信息，请参见第 16.1.4 节（第 853 页）。

类 `basic_ios<>` 有两个实例化，针对最常用的两种字符类型：

```
namespace std {
  typedef basic_ios<char> ios;
  typedef basic_ios<wchar_t> wios;
}
```

类型 `ios` 对应于 AT&T“老式”IOStream 库的基类，可用于旧 C++ 程序的兼容性。

`basic_ios` 使用的流缓冲区类定义类似：

```
namespace std {
  template <typename charT,
            typename traits = char_traits<charT> >
  class basic_streambuf;
  typedef basic_streambuf<char> streambuf;
  typedef basic_streambuf<wchar_t> wstreambuf;
}
```

当然，类模板 `basic_istream<>`、`basic_ostream<>` 和 `basic_iostream<>` 也使用字符类型和特征类进行参数化：

```
namespace std {
  template <typename charT,
            typename traits = char_traits<charT> >
  class basic_istream;

  template <typename charT,
            typename traits = char_traits<charT> >
  class basic_ostream;

  template <typename charT,
            typename traits = char_traits<charT> >
  class basic_iostream;
}
```

³ 我使用术语 *文件结束* 表示“输入数据的末尾”。这对应于 C 中的常量 EOF。

⁴ 自 C++11 起，为 `char16_t` 和 `char32_t` 提供了字符特征。

与其他类一样，也有针对两个最重要字符类型的实例化的类型定义：

```
namespace std {
    typedef basic_istream<char>  istream;
    typedef basic_istream<wchar_t> wistream;

    typedef basic_ostream<char>  ostream;
    typedef basic_ostream<wchar_t> wostream;

    typedef basic_iostream<char>  iostream;
    typedef basic_iostream<wchar_t> wiostream;
}
```

类型 istream 和 ostream 是西半球通常使用的类型，在那里 8 位字符集就足够了。³ wchar_t 允许使用超过 8 位的字符集（参见第 16.1 节，第 850 页）。请注意，对于类型 char16_t 和 char32_t，C++ 标准库不提供相应的实例化。

C++ 标准库提供了用于文件（参见第 15.9 节，第 791 页）和字符串（参见第 15.10 节，第 802 页）的格式化 I/O 的其他流类。

## 15.2.2 全局流对象

为流类定义了几个全局流对象。这些对象用于访问先前为流提到的标准 I/O 通道，char 作为字符类型，并为使用 wchar_t 作为字符类型的流提供一组相应的对象（参见表 15.2）。

| 类型 | 名称 | 用途 |
| :--- | :--- | :--- |
| istream | cin | 从标准输入通道读取输入 |
| ostream | cout | 将“正常”输出写入标准输出通道 |
| ostream | cerr | 将错误消息写入标准错误通道 |
| ostream | clog | 将日志消息写入标准日志通道 |
| wistream | wcin | 从标准输入通道读取宽字符输入 |
| wostream | wcout | 将“正常”宽字符输出写入标准输出通道 |
| wostream | wcerr | 将宽字符错误消息写入标准错误通道 |
| wostream | wclog | 将宽字符日志消息写入标准日志通道 |

默认情况下，这些标准流与 C 的标准流同步。也就是说，C++ 标准库确保 C++ 流和 C 流混合输出的顺序得到保留。在写入数据之前，标准 C++ 流的任何缓冲区都会刷新相应 C 流的缓冲区，反之亦然。当然，这种同步需要一些时间。如果没有必要，可以在执行任何输入或输出之前调用 sync_with_stdio(false) 来关闭它（参见第 15.14.1 节，第 845 页）。

5 类 istream_withassign、ostream_withassign 和 iostream_withassign（分别派生自 istream、ostream 和 iostream）存在于一些旧流库中，但不被标准支持。相应的功能以不同方式实现（参见第 15.12.3 节，第 822 页）。

## 15.2.3 头文件

流类的定义分散在多个头文件中：

- `<iosfwd>` 包含流类的前置声明。此头文件是必要的，因为不再允许使用简单的前置声明，例如 class ostream。

- `<streambuf>` 包含流缓冲区类（basic_streambuf<>）的定义

- `<istream>` 包含仅支持输入的类（basic_istream<> 和 basic_iostream<>）以及同时支持输入和输出的类（basic_iostream<>）的定义

- `<ostream>` 包含输出流类（basic_ostream<>）的定义

- `<iostream>` 包含全局流对象的声明，例如 cin 和 cout。

大多数头文件存在是为了 C++ 标准库的内部组织。对于应用程序员，为流类声明包含 <iosfwd> 以及在分别使用输入或输出函数时包含 <iostream> 或 <ostream> 应该就足够了。只有在要使用标准流对象时，才应包含头文件 <iostream>。对于某些实现，每个包含此头文件的翻译单元在启动时都会执行一些代码。执行的代码并不昂贵，但需要加载可执行文件的相应页面，这可能相当昂贵。通常，只应包含定义必要“东西”的头文件。特别是，头文件应仅包含 <iosfwd>，相应的实现文件随后应包含带有完整定义的头文件。

对于特殊流功能，例如参数化操纵符、文件流或字符串流，还有其他头文件：<iomanip>、<fstream>、<sstream> 和 <strstream>。有关这些头文件的详细信息将在介绍这些特殊功能的章节中提供。

6 乍一看，<iostream> 可能不是声明输入和输出类的合理选择。但是，因为每个包含 <iostream> 的翻译单元在启动时可能存在一些初始化开销（有关详细信息，请参见以下段落），因此将输入和输出的声明放入了 <iostream>。

