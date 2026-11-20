

```cpp
cout << "Max : " << FLT_MAX << "\t" << DBL_MAX << "\t" << LDBL_MAX << endl;
```

## 用户指定的字面量

C++ 语言拥有多种内置字面量（数值、字符、字符串、布尔和指针），以及一组可用于指定它们的前缀和后缀。字面量包含后缀或前缀。

### 示例：

```cpp
auto b = true; // boolean
auto s = "sam"; // const char [7]
auto i = 18; // int
auto d = 18.0; // double
// with prefixes
auto w = L"Hello"; // const wchar_t[5]
auto h = 0xBAD; // int (in hexadecimal representation)
// with suffixes
auto a = 18u; // unsigned int
auto l = 18l; // signed long
auto f = 18.0f; // float
```

C++11 标准引入了构造用户定义字面量的功能，即带有用户定义后缀的内置类型字面量（整数、浮点数、字符或字符串）。用户定义字面量允许你使用内置字面量值加上用户定义后缀来创建新对象。

```cpp
auto temp = 77_fah;
auto size = 1_KB;
auto emp = "marius"_dev;
```

## 已处理（Cooked）

字面量 0xBAD 在原始形式中为字符 '0', 'x', 'B', 'A', 'D'，是编译器解释的字符类型；字面量 0xBAD 在已处理形式中为整数 2898。

### 用户指定的字面量

- 仅支持后缀形式；不支持定义前缀；
- 必须以下划线 ('_') 开头；标准保留所有以下划线以外的字符开头的后缀。
- 它既可用于原始形式也可用于已处理形式；仅能在已处理形式中展开的字符串反映了例外。

### 已处理字面量

对于已处理字面量，字面量操作符具有以下形式：

### 示例

```cpp
OutputType operator "" _suffix(InputType);
```

### 仅允许少数几种输入形式

整数字面量（十进制、八进制、十六进制或二进制）的类型为 unsigned long long。

### 示例：

```cpp
OutputType operator "" _suffix(unsigned long long);
```

### 浮点类型的类型为 long double

示例：

```cpp
OutputType operator "" _suffix(long double);
```

### 字符类型：

示例

```cpp
OutputType operator "" _suffix(char);
OutputType operator "" _suffix(wchar_t);
OutputType operator "" _suffix(char16_t);
OutputType operator "" _suffix(char32_t);
```

## 原始字面量（Raw）

仅整数和浮点类型支持原始字面量。原始字面量的字面量操作符如下（请注意，操作符不带第二个参数来指定字符串的大小；字符串以空字符结尾）：

```cpp
OutputType operator "" _suffix(const char*);
```

要解析此字符数组，可以使用循环、变量定义、函数调用和其他方法。因此，这种字面量操作符不能是 constexpr，这意味着它无法在编译时求值。

可变模板字面量操作符是处理原始字面量的另一种选择。可变模板字面量操作符的目的是在编译时执行字面量转换。字面量操作符模板具有以下格式：

```cpp
template<char... chars> OutputType operator "" _suffix();
```

请考虑以下示例，在其中我们定义了一个 4 KB 缓冲区：

```cpp
std::array<unsigned char, 4_KB> buffer;
```

这与以下语句相同：

```cpp
std::array<unsigned char, 4096> buffer;
```

数组的大小应在编译时指定，如果字面量操作符不是 constexpr，编译器在声明缓冲区变量时会抛出错误。用户定义的字面量仍将在运行时情况下使用，例如在缩放向量时。

```cpp
std::vector<unsigned char> buffer(4_KB);
```

字面量操作符的返回类型可以是任何类型；与前面的示例不同，它没有内置类型。我们可以使用以下类层次结构构造用户定义字面量，以实现开发者和质量保证对象的开发：

### 示例

```cpp
class Emp
{
    std::string name;
public:
    Emp(std::string const & name)
    :name(name) {}
    std::string getName() const { return name; }
};

class Dev : public Emp
{
public:
    using Emp::Emp;
};

class QualityAssurer : public Emp
{
public:
    using Emp::Emp;
};

QualityAssurer op "" _dev(char const * text,
std::size_t const size)
{
    return QualityAssurer(std::string(text, text +
    size));
}

QualityAssurer op "" _qa(char const * text,
std::size_t const size)
{
    return QualityAssurer(std::string(text,
    text + size));
}

int main()
{
    auto e = "mari"_dev;
    auto d = "Tia"_qa;
    std::cout << d.getName() << std::endl;
    std::cout << e.getName() << std::endl;

    return 0;
}
```

## 标准用户定义字面量

C++14 中定义了多个字面量操作符：

- 用于构造 std::complex，请使用操作符 `operator""if`、`operator""i` 和 `operator""il`。

### 示例：

```cpp
#include <complex>

int main()
{
    using namespace std::literals::complex_literals;
    std::complex<double> c = 1.0 + i;
}
```

- operator""min、operator""s、operator""us、operator""h 用于创建 std::chrono::duration 值。

### 示例

```cpp
#include <chrono>
int main()
{
    using namespace std::literals::chrono_literals;
    auto timer = 2h + 20min + 20s;
}
```

- 用于将字符数组字面量转换为 std::basic_string，请使用操作符 `""s`。

### 示例

```cpp
int main()
{
    using namespace std::string_literals;
    std::string d1 = "text\0"; // d1 = "text"
    std::string d2 = "text\0"s; // d2 = "text\0"
}
```

## 字符串助手

字符串助手文件包含用于帮助字符串操作的方法。

- 加载此助手
- 可用函数

以下代码用于加载此助手：

### 语法：

```php
$this->load->helper('string');
```

### 可用函数：

有以下函数可用：

### 语法：

```php
random_string([$type = 'alnum' [, $len = 8]])
```

### 参数：

- $type (string)：随机化类型
- $len (int)：输出字符串长度

返回：一个随机字符串

返回类型：string

你提供的类型和长度用于生成随机字符串。它可用于创建密码或生成随机哈希。

第一个参数确定字符串的类型，第二个参数指定其长度。有多个选项可用：

- alpha：仅由小写和大写字符组成的字符串。
- alnum：包含小写和大写字符的字母数字字符串。
- basic：基于 mt rand 的随机数（）。
- numeric：数字字符串。
- nozero：nozero 是不包含零的数字字符串。
- md5：基于 md5() 的加密随机数（固定长度为 32）。
- sha1：sha1() 生成加密随机数（固定长度为 40）。

### 示例：

```php
echo random_string('alnum', 26);
```

- increment_string($str, $separator = '_', $first = 2)

### 参数：

- $str (string)：要输入的字符串
- $separator (string)：使用分隔符追加重复数字
- $first (int)：开始的数字

返回：长度已增加的字符串

返回类型：string

将数字追加到字符串或增加数字以使其递增。使用此工具，创建文件的“副本”或使用不同标题或 slug 复制数据库信息轻而易举。

### 示例：

```php
echo increment_string('file', '_'); //
echo increment_string('file', '-', 3);
echo increment_string('file_5');
```

- alternator($args)

### 参数：

- $args (mixed)：参数数量不定。

返回：交替字符串

返回类型：mixed

在循环中循环时，此功能允许你在两个或多个对象之间交替。

### 示例：

```php
for ($i = 0; $i < 10; $i++)
{
    echo alternator('string one',
                    'string two');
}
```

你可以添加任意数量的参数，循环的每次迭代后将返回下一个项目。

### 示例：

```php
for ($i = 0; $i < 10; $i++)
{
    echo alternator('one', 'two',
                    'three', 'four', 'five');
}
```

- repeater($data[, $num = 1])

### 参数：

- $data (string)：输入
- $num (int)：应重复的次数

