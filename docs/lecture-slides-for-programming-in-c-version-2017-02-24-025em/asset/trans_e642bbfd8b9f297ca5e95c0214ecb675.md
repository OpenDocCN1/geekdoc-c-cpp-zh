

数组是一种或多个相同类型对象的集合，这些对象在内存中连续存储

数组中的每个元素由（唯一）整数索引标识，索引从零开始

数组用 [] 表示

示例：

```cpp
double x[10]; // array of 10 doubles
int data[512][512]; // 512 by 512 array of ints
```

数组元素通过下标运算符 [] 访问

示例：

```cpp
int x[10];
// elements of arrays are x[0], x[1], ..., x[9]
```

在 C++ 中很少需要使用数组

请改用 std::array 或 std::vector 类型（因为与数组相比，它们有许多实际优势）

稍后将重新介绍 std::array 和 std::vector 类型

## 数组示例

- 代码：

```cpp
int a[4] = {1, 2, 3, 4};
```

- 假设（针对某个完全虚构的 C++ 语言实现）：

  - sizeof(int) 为 4

  - 数组 a 从地址 1000 开始

- 内存布局：

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 1 | a[0] |
| 1004 | 2 | a[1] |
| 1008 | 3 | a[2] |
| 1012 | 4 | a[3] |

- 指针是一种对象，其值是存储另一个对象的内存地址

- 指向类型 T 对象的指针表示为 T*

- 空指针是特殊的指针值，不指向任何有效内存位置

- 空指针值由 nullptr 关键字提供

- 访问指针所指向的对象称为解引用

- 解引用指针通过间接运算符（即“*”）执行

- 如果 p 是指针，则 *p 是指针所指向的对象

- 如果 x 是类型 T 的对象，则 &x 是对象的地址（其类型为 T*）

- 示例：

```cpp
char c;
char* cp = nullptr; // cp is pointer to char
char* cp2 = &c; // cp2 is pointer to char
```

- 代码：

```cpp
int i = 42;
int* p = &i;
assert (*p == 42);
```

- 假设（针对某个完全虚构的 C++ 语言实现）：

  - sizeof(int) 为 4

  - sizeof(int*) 为 4

  - &i 是 ((int*) 1000)

  - &p 是 ((int*) 1004)

- 内存布局：

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 42 | i |
| 1004 | 1000 | p |

- 引用是已存在对象的别名（即昵称）

- 两种引用：

  - 左值引用

  - 右值引用

- 指向类型 T 对象的左值引用表示为 T&

- 指向类型 T 对象的右值引用表示为 T&&

- 初始化引用称为引用绑定

- 左值引用和右值引用在绑定属性上有所不同（即引用可以绑定到什么样的对象）

- 在大多数情况下，通常需要左值引用

- 右值引用用于移动构造函数和移动赋值运算符的上下文中（稍后讨论）

- 示例：

```cpp
int x;
int& y = x; // y is lvalue reference to int
int&& tmp = 3; // tmp is rvalue reference to int
```

- 代码：

```cpp
int i = 42;
int& j = i;
assert(j == 42);
```

- 假设（针对某个完全虚构的 C++ 语言实现）：

  - sizeof(int) 为 4

  - &i 是 ((int*)1000)

- 内存布局：

| 地址 | 值 | 名称 |
|---|---|---|
| 1000 | 42 | i, j |

假设：sizeof(int) 为 4，sizeof(int*) 为 4

```cpp
int i = 0;
int j = 1;
int k = 2;
```

| 地址 | 值 | 符号 |
|---|---|---|
| 100 | 0 | i |
| 104 | 1 | j |
| 108 | 2 | k |

i = 3; 与 j = 3; 有何不同？

```cpp
int i = 0;
int& j = i;
int k = 1;
```

| 地址 | 值 | 符号 |
|---|---|---|
| 100 | 0 | i, j |
| 104 | 1 | k |

i = 3; 与 j = 3; 有何不同？

```cpp
int i = 0;
int* j = &i;
```

| 地址 | 值 | 符号 |
|---|---|---|
| 100 | 0 | i |
| 104 | 100 | j |

i = 3; 与 *j = 3; 有何不同？

## 引用与指针的对比

- 引用和指针相似之处在于两者都可用于引用其他实体（例如对象或函数）

- 引用与指针之间的两个关键区别：

  - 引用必须指向某个对象，而指针可以具有空值（`nullptr`）

  - 引用不能重新绑定，而指针可以更改为指向不同的实体

- 引用的语法比指针更简洁，因为指针在每次使用时都必须解引用（解引用操作往往会使代码变得杂乱）

- 使用指针通常意味着需要进行内存管理（即内存分配、释放等），如果处理不当，内存管理可能会引入多种错误

- 在编写代码时，常常需要决定使用指针还是引用

- 通常建议优先使用引用而非指针，除非有充分理由不这样做，例如：

  - 必须能够处理引用空对象的情况

  - 必须能够更改所引用的实体

- 枚举类型提供了一种描述值范围的方法，这些值由名为枚举常量的命名常量表示

- 枚举类型的对象可以取任何一个枚举常量作为其值

- 枚举常量的值由某种整型表示

- 枚举常量可以被赋予特定值（该值可能为负数）

- 如果未为枚举常量赋予特定值，则如果它是枚举中的第一个枚举常量，其值默认为零；否则其值为前一个枚举常量的值加一

- 示例：

```cpp
enum Suit {
  Clubs, Diamonds, Hearts, Spades
};
    
Suit suit = Clubs;
```

- 示例：

```cpp
enum Suit {
  Clubs = 1, Diamonds = 2, Hearts = 4, Spades = 8
};
```

## 作用域枚举

- 作用域枚举与非作用域枚举类似，但有以下区别：

  - 所有枚举常量都放在枚举本身的作用域中

  - 用于存储枚举常量值的整型可以显式指定

  - 涉及作用域枚举的转换更严格（即更类型安全）

- 在 enum 关键字后添加 class 或 struct 可使枚举成为作用域枚举

- 作用域解析运算符（即“::”）用于访问枚举常量

- 可能应该优先使用作用域枚举而非非作用域枚举

- 示例：

```cpp
enum struct Season {
    spring, summer, fall, winter
};

enum struct Suit : unsigned char {
    clubs, diamonds, hearts, spades
};

Season season = Season::summer;
Suit suit = Suit::spades;
```

- typedef 关键字用于为现有类型创建别名

- 示例：

```cpp
typedef long long BigInt;
BigInt i; // i has type long long
typedef char* CharPtr;
CharPtr p; // p has type char*
```

## 使用 using 语句的类型别名

- using 语句可用于为现有类型创建别名

- 可能更倾向于使用 using 语句而非 typedef

- 示例：

```cpp
using BigInt = long long;
BigInt i; // i has type long long

using CharPtr = char*;
CharPtr p; // p has type char*
```

- 翻译单元：C++ 中的基本编译单位（即单个源代码文件及其直接和间接包含的所有头文件）

- extern 关键字用于在单独的翻译单元中声明对象/函数

- 示例：

```cpp
extern int evil_global_variable;
// declaration only
// actual definition in another file
```

const 限定符指定对象的值是常量（即不能更改）

应用于对象本身的限定符称为顶层限定符

以下定义了值为 42 且不可修改的 int 类型 x：
`const int x = 42;`

示例：

```cpp
const int x = 42;
x = 13; // ERROR: x is const
const int& x1 = x; // OK
const int* p1 = &x; // OK
int& x2 = x; // ERROR: x const, x2 not const
int* p2 = &x; // ERROR: x const, *p2 not const
```

示例：

```cpp
int x = 0;
const int& y = x;
x = 42; // OK
// y also changed to 42 since y refers to x
// y cannot be used to change x, however
// i.e., the following would cause compile error:
// y = 24; // ERROR: y is const
```

## 示例：const 限定符与非指针/非引用类型

```
with types that are not pointer or reference types, const
  can only be applied to object itself (i.e., top level)
object itself may be const or non-const

int i = 0; // non-const int object
const int ci = 0; // const int object

i = 42; // OK: can modify non-const object
ci = 42; // ERROR: cannot modify const object

i = ci; // OK: can modify non-const object
ci = i; // ERROR: cannot modify const object
```

