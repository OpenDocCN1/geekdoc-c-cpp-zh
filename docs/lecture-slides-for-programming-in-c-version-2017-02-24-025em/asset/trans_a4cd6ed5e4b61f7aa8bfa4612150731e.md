

## 第 2.3.1 节
## 对象、类型和值

## 基本类型

- 布尔类型：**bool**
- 字符类型：
  - **char**（可能是有符号或无符号）
  - **signed char**
  - **unsigned char**
  - **char16_t**
  - **char32_t**
  - **wchar_t**
- **char** 是与 **signed char** 和 **unsigned char** 不同的类型
- 标准有符号整数类型：
  - **signed char**
  - **signed short int**
  - **signed int**
  - **signed long int**
  - **signed long long int**
- 标准无符号整数类型：
  - **unsigned char**
  - **unsigned short int**
  - **unsigned int**
  - **unsigned long int**
  - **unsigned long long int**
- 在（非字符）整数类型名称中，可省略 "int"（例如，"unsigned" 等价于 "unsigned int"，"signed" 等价于 "signed int"）
- 在有符号整数类型名称中，可省略 "signed"（signed char 除外）（例如，"int" 等价于 "signed int"）
- 布尔类型、字符类型以及（有符号和无符号）整数类型统称为整型类型
- 整型类型必须使用二进制位值表示法；允许使用补码、反码和原码表示法
- 浮点类型：
  - float
  - double
  - long double
- void（即不完整/无值）类型：void
- 空指针类型：std::nullptr_t（定义在头文件 cstddef 中）

## 字面量

- 字面量（又称字面常量）是按其预期解释方式原样写出的值
- 字面量示例：
  - "Hello, world"
  - "Bjarne"
  - 'a'
  - 'A'
  - 123
  - 123U
  - 1'000'000'000
  - 3.1415
  - 1.0L
  - 1.23456789e-10
- 字符字面量由可选前缀后跟单引号括起来的一个或多个字符组成
- 字符字面量的类型由前缀（或无前缀）确定，如下所示：

| 前缀 | 字面量 | 类型 |
|---|---|---|
| 无 | 普通 | 通常为 `char`（特殊情况下为 `int`） |
| u8 [自 C++17 起] | UTF-8 | `char` |
| u | UCS-2 | `char16_t` |
| U | UCS-4 | `char32_t` |
| L | 宽字符 | `wchar_t` |

- 特殊字符可通过转义序列表示：

| 字符 | 转义序列 |
|---|---|
| 换行 (LF) | `\n` |
| 水平制表符 (HT) | `\t` |
| 垂直制表符 (VT) | `\v` |
| 退格 (BS) | `\b` |
| 回车 (CR) | `\r` |
| 换页 (FF) | `\f` |
| 警报 (BEL) | `\a` |
| 反斜杠 (\) | `\` |
| 问号 (?) | `\?` |
| 单引号 (') | `\'` |
| 双引号 (") | `"` |
| 八进制数 ooo | `\ooo` |
| 十六进制数 hhh | `\xhhh` |

- 字符字面量示例：

```
'a' '1' '!' '\n' u'a' U'a' L'a' u8'a'
```

- 十进制数字字符在值上保证是连续的（例如，'1' 必须等于 '0' + 1）
- 对于普通字符字面量，字母字符在值上*不*保证是连续的（例如，'b' 不一定等于 'a' + 1）

- 字符串字面量由可选前缀后跟双引号括起来的零个或多个字符组成
- 字符串字面量具有字符数组类型
- 字符串字面量的类型由前缀（或无前缀）确定，如下所示：

| 前缀 | 字面量 | 类型 |
|---|---|---|
| 无 | 窄字符 | `const char[]` |
| u8 | UTF-8 | `const char[]` |
| u | UTF-16 | `const char16_t[]` |
| U | UTF-32 | `const char32_t[]` |
| L | 宽字符 | `const wchar_t[]` |

- 字符串字面量示例：
  - "Hello, World!\n"
  - "123"
  - "ABCDEFG"
- 相邻字符串字面量会被连接（例如，"Hel" "lo" 等价于 "Hello"）
- 字符串字面量隐式以空字符终止（即 '\0'）
- 例如，"Hi" 表示 'H' 后跟 'i' 后跟 '\0'

- 可以用十进制、二进制、十六进制和八进制指定
- 进制由前缀（或无前缀）指示，如下所示：

| 前缀 | 进制 |
|---|---|
| 无 | 十进制 |
| 以 0 开头 | 八进制 |
| 0b 或 0B | 二进制 |
| 0x 或 0X | 十六进制 |

- 可以指定各种后缀来控制字面量的类型：
  - u 或 U
  - l 或 L
  - u 或 U 与 l 或 L 同时使用
  - ll 或 LL
  - u 或 U 与 ll 或 LL 同时使用
- 可以使用单引号作为数字分隔符（例如，1'000'000）
- 整数字面量示例：

```
42
1'000'000'000'000ULL
0xdeadU
```

- 整数字面量始终为非负数；例如，-1 是对整数字面量 1 应用取负运算的结果

## 整数字面量（续）

| 后缀 | 十进制字面量 | 非十进制字面量 |
|---|---|---|
| 无 | int<br>long int<br>long long int | int<br>unsigned int<br>long int<br>unsigned long int<br>long long int<br>unsigned long long int |
| u 或 U | unsigned int<br>unsigned long int<br>unsigned long long int | unsigned int<br>unsigned long int<br>unsigned long long int |
| l 或 L | long int<br>long long int | long int<br>unsigned long int<br>long long int<br>unsigned long long int |
| u 或 U<br>和 l 或 L 同时使用 | unsigned long int<br>unsigned long long int | unsigned long int<br>unsigned long long int |
| ll 或 LL | long long int | long long int<br>unsigned long long int |
| u 或 U<br>和 ll 或 LL 同时使用 | unsigned long long int | unsigned long long int |

- 字面量的类型由后缀（或无后缀）指示，如下所示：

| 后缀 | 类型 |
| :--- | :--- |
| 无 | double |
| f 或 F | float |
| l 或 L | long double |

- double 字面量示例：
  - 1.414
  - 1.25e-8

- float 字面量示例：
  - 1.414f
  - 1.25e-8f

- long double 字面量示例：
  - 1.5L
  - 1.25e-20L

- 浮点字面量始终为非负数；例如，-1.0 是对字面量 1.0 应用取负运算符的结果

- 布尔字面量：

true

false

- 指针字面量：

nullptr

## 声明和定义

- 声明为类型、对象（即变量）或函数引入标识符（不一定提供有关标识符的完整信息）
- 对于对象，指定对象的类型
- 对于函数，指定参数的数量、每个参数的类型以及返回值的类型（如果未自动推断）
- 每个标识符在使用（即引用）之前必须先声明
- 定义提供有关标识符的完整信息，并导致与标识符关联的实体（如果有）被创建
- 对于类型，提供类型的完整详细信息
- 对于对象，导致为对象分配存储并创建对象
- 对于函数，提供函数体的代码
- 对于对象，在大多数（但不是全部）上下文中，声明对象也会定义它
- 可以多次声明标识符，但只能定义一次
- 上述术语经常被滥用，“声明”和“定义”常被混用

## 声明和定义示例

```cpp
int count; // declare and define count
extern double alpha; // (only) declare alpha
```

```cpp
void func() { // declare and define func
    int n; // declare and define n
    double x = 1.0; // declare and define x
    // ...
}
```

```cpp
bool isOdd(int); // declare isOdd
bool isOdd(int x); // declare isOdd (x ignored)
```

```cpp
bool isOdd(int x) { // declare and define isOdd
    return x % 2;
}
```

```cpp
struct Thing; // declare Thing
```

```cpp
struct Vector2 { // declare and define Vector2
    double x;
    double y;
};
```

- 变量声明（又称对象声明）引入命名对象的标识符并指定对象的类型
- 变量定义（又称对象定义）提供变量声明中包含的所有信息，并导致对象被创建（例如，为对象分配存储）
- 示例：

```cpp
int count;
// declare and define count
double alpha;
// declare and define alpha
extern double gamma;
// declare (but do not define) gamma
```

