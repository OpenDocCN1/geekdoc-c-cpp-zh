

有经验的 C++ 程序员认识到，成功的程序会在全世界使用。即使你最初编写程序时没有考虑国际受众，也不应该阻止自己在以后进行 _本地化_，即使软件具有本地感知能力。

## 字符串字面量本地化

本地化的一个关键方面是，你绝不应该在源代码中放置任何本地语言的字面量字符串，除非是针对开发者的调试字符串。在 Microsoft Windows 应用程序中，这是通过将字符串放在 `STRINGTABLE` 资源中来实现的。大多数其他平台提供类似功能。如果你需要将应用程序翻译成另一种语言，翻译这些资源应该就是所有需要做的事情，而无需进行任何源代码更改。有可用的工具可以帮助你完成此翻译过程。

要使你的源代码可本地化，你不应该使用 `cout` 从字符串字面量组合句子，即使单个字面量可以本地化。例如：

```
cout << "Read " << n << " bytes" << endl;
```

这个 `cout` 语句无法本地化为荷兰语，因为它需要重新排序单词。荷兰语语句如下：

```
cout << n << " bytes gelezen" << endl;
```

为了确保你可以正确地本地化这个 `cout` 语句，你可以按如下方式实现：

```
cout << Format(IDS_TRANSFERRED, n) << endl;
```

`IDS_TRANSFERRED` 是字符串资源表中一个条目的名称。对于英文版本，`IDS_TRANSFERRED` 可以定义为 "读取 $1 个字节"，而资源的荷兰语版本可以定义为 "$1 个字节已读取"。`Format()` 函数加载字符串资源并用 `n` 的值替换 $1。

## 宽字符

将字符视为字节的问题在于，并非所有语言或 _字符集_ 都能完全用 8 位（即 1 字节）表示。C++ 有一个名为 `wchar_t` 的内置类型，用于存储 _宽字符_。带有非 ASCII（美国）字符的语言，例如日语和阿拉伯语，可以在 C++ 中使用 `wchar_t` 表示。但是，C++ 标准未定义 `wchar_t` 的大小。有些编译器使用 16 位，而其他编译器使用 32 位。要编写可移植软件，假设 `sizeof(wchar_t)` 是任何特定数值都是不安全的。

如果你的程序有可能在非西方字符集环境中使用（提示：确实会！），你应该从一开始就使用宽字符。使用 `wchar_t` 时，字符串和字符字面量前加字母 `L` 以指示应使用宽字符编码。例如，要将 `wchar_t` 字符初始化为字母 `m`，你可以这样写：

```
wchar_t myWideCharacter = L'm';
```

大多数常用类型和类都有宽字符版本。宽 `string` 类是 `wstring`。“前缀字母 w”模式也适用于流。宽字符文件输出流由 `wofstream` 处理，输入由 `wifstream` 处理。发音这些类名（“woof-stream”，“whiff-stream”）的乐趣足以让你的程序具备本地感知能力！流在第 15 章中详细讨论。

除了 `cout`、`cin`、`cerr` 和 `clog` 之外，还有内置控制台和错误流的宽版本，分别称为 `wcout`、`wcin`、`wcerr` 和 `wclog`。使用它们与使用非宽版本没有区别：

![](img/54b594caaf7430c479dc1b5dd490a4e6_550_0.png)

```
wcout << L"I am wide-character aware." << endl;
```

代码片段来自 WideStrings/wcout.cpp

## 非西方字符集

宽字符是一大进步，因为它们增加了定义单个字符所需的空间。下一步是弄清楚如何使用该空间。在宽字符集中，就像在 ASCII 中一样，一个数字对应一个特定的字形。唯一的区别是每个数字不再适合 8 位。字符到数字的映射（现在称为 `code points`）要大得多，因为它除了英语程序员熟悉的字符外，还处理许多不同的字符集。

由国际标准 ISO 10646 定义的通用字符集 (UCS) 和 Unicode 都是标准化的字符集。它们包含大约十万个抽象字符，每个字符都由一个明确的名称和一个称为其代码点的整数标识。相同的字符和相同的数字在两个标准中都存在。两者都有特定的 `encodings` 可供使用。例如，UTF-8 是一种 Unicode 编码，其中 Unicode 字符使用一到四个 8 位字节进行编码。UTF-16 将 Unicode 字符编码为一个或两个 16 位值，而 UTF-32 将 Unicode 字符编码为恰好 32 位。

不同的应用程序可以使用不同的编码。不幸的是，C++ 标准未指定宽字符（`wchar_t`）的大小。在 Windows 上它是 16 位，而在其他平台上可能是 32 位。在跨平台代码中使用宽字符进行字符编码时，你需要意识到这一点。为了帮助解决此问题，C++11 引入了两种新字符类型：`char16_t` 和 `char32_t`。以下列表概述了 C++11 支持的所有字符类型：

- `char`: 存储 8 位。可用于存储 ASCII 字符，或作为存储 UTF-8 编码 Unicode 字符的基本构建块，其中一个 Unicode 字符编码为一到四个 `char`。
- `char16_t`: 存储 16 位。可用作 UTF-16 编码 Unicode 字符的基本构建块，其中一个 Unicode 字符编码为一个或两个 `char16_t`。
- `char32_t`: 存储 32 位。可用于存储 UTF-32 编码 Unicode 字符，作为一个 `char32_t`。
- `wchar_t`: 存储编译器特定大小和编码的宽字符。

使用 `char16_t` 和 `char32_t` 而不是 `wchar_t` 的好处是，`char16_t` 和 `char32_t` 的大小与编译器无关，而 `wchar_t` 的大小取决于你的编译器。

标准还定义了以下两个宏：

- `__STDC_UTF_32__`: 如果已定义此宏，则类型 `char32_t` 表示 UTF-32 编码。如果未定义，则类型 `char32_t` 具有编译器相关的编码。
- `__STDC_UTF_16__`: 如果已定义此宏，则类型 `char16_t` 表示 UTF-16 编码。如果未定义，则类型 `char16_t` 具有编译器相关的编码。

C++11 在现有 L 前缀的基础上定义了三个新的字符串前缀。支持的字符串前缀完整集合如下：

- u8: 带有 UTF-8 编码的 `char` 字符串字面量。
- u: `char16_t` 字符串字面量，如果定义了 `__STDC_UTF_16__`，则可以是 UTF-16。
- U: `char32_t` 字符串字面量，如果定义了 `__STDC_UTF_32__`，则可以是 UTF-32。
- L: 带有编译器相关编码的 `wchar_t` 字符串字面量。

所有这些字符串字面量也可以与本章前面看到的原始字符串字面量结合使用。例如：

![](img/54b594caaf7430c479dc1b5dd490a4e6_551_0.png)

```
const char* s1 = u8R"(Raw UTF-8 encoded string literal)";
const wchar_t* s2 = LR"(Raw wide string literal)";
const char16_t* s3 = uR"(Raw char16_t string literal)";
const char32_t* s4 = UR"(Raw char32_t string literal)";
```

代码片段来自 CharTypes/CharTypes.cpp

如果你使用 Unicode 编码，例如通过使用 u8 UTF-8 字符串字面量或指定 __STDC_UTF_16__ 或 __STDC_UTF_32__，则可以使用 \uABCD 表示法在非原始字符串字面量中插入特定的 Unicode 代码点。例如，\u03C0 表示 PI 字符，\u00B2 表示 2 字符。以下代码打印 "π r²"：

![](img/54b594caaf7430c479dc1b5dd490a4e6_551_1.png)

```
const char* formula = u8"\u03C0 r \u00B2";
cout << formula << endl;
```

代码片段来自 CharTypes/CharTypes.cpp

C++ 字符串库也已扩展，以包含两个新的 typedef 来处理新的字符类型：

- `typedef basic_string<char16_t> u16string;`
- `typedef basic_string<char32_t> u32string;`

此外，还包含以下四个与 `char16_t` 和 `char32_t` 相关的新转换函数：mbrtoc16、c16rtomb、mbrtoc32 和 c32rtomb。

