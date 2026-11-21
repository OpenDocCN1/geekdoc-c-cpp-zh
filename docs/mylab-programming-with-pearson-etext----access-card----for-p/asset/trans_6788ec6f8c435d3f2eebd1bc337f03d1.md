

## 字符串函数

| 函数声明 | 描述 | 头文件 |
|---|---|---|
| `int atoi(const char[]);` | 将字符串转换为整数。 | cstdlib |
| `long atol(const char[]);` | 将字符串转换为长整数。 | cstdlib |
| `double atof(const char a[]);` | 将字符串转换为双精度浮点数。 | cstdlib |
| `strcat(String_Variable, String_Expression);` | 将 String_Expression 的值追加到 String_Variable 中字符串的末尾。 | cstring |
| `strcmp(String_Exp1, String_Exp2)` | 如果两个字符串表达式的值不同，则返回 true；否则返回 False。 | cstring |
| `strcpy(String_Variable, String_Expression);` | 将 String_Variable 的值更改为 String_Expression 的值。 | cstring |
| `strlen(String_Expression)` | 返回 String_Expression 的长度。 | cstring |
| `strncat(String_Variable, String_Expression, Limit);` | 与 strcat 相同，但最多只追加 Limit 个字符。 | cstring |
| `strncmp(String_Exp1, String_Exp2, Limit)` | 与 strcmp 相同，但最多只比较 Limit 个字符。 | cstring |
| `strncpy(String_Variable, String_Expression, Limit);` | 与 strcpy 相同，但最多只复制 Limit 个字符。 | cstring |
| `strstr(String_Expression, Pattern)` | 返回指向 String_Expression 中字符串 Pattern 第一次出现位置的指针。如果未找到 Pattern，则返回 NULL 指针。 | cstring |
| `strchr(String_Expression, Character)` | 返回指向 String_Expression 中字符 Character 第一次出现位置的指针。如果未找到 Character，则返回 NULL 指针。 | cstring |
| `strrchr(String_Expression, Character)` | 返回指向 String_Expression 中字符 Character 最后一次出现位置的指针。如果未找到 Character，则返回 NULL 指针。 | cstring |

1 某些实现将其放在 cmath 中。
2 根据 String_Exp1 是小于、等于还是大于 String_Exp2，分别返回小于零、等于零或大于零的整数。排序为字典序排列。

## 随机数生成器

| 函数声明 | 描述 | 头文件 |
| :--- | :--- | :--- |
| `int random(int);` | 调用 random(n) 返回一个大于等于 0 且小于等于 n-1 的伪随机整数。（并非所有实现都可用。如果不可用，则必须使用 rand。） | cstdlib |
| `int rand();` | 调用 rand() 返回一个大于等于 0 且小于等于 RAND_MAX 的伪随机整数。RAND_MAX 是在 cstdlib 中定义的预定义整数常量。RAND_MAX 的值取决于实现，但至少为 32767。 | cstdlib |
| `void srand(unsigned int);`<br>(unsigned int 类型是一种仅允许非负值的整数类型。你可以将参数类型视为 int，但限制其必须为非负。) | 重新初始化随机数生成器。参数是种子。多次使用相同参数调用 srand 会导致 rand 或 random（无论你使用哪个）生成相同的伪随机数序列。如果在没有先前调用 srand 的情况下调用 rand 或 random，则生成的数字序列与调用了参数为 1 的 srand 相同。 | cstdlib |

## 三角函数

这些函数使用弧度，而不是角度。

| 函数声明 | 描述 | 头文件 |
| :--- | :--- | :--- |
| `double acos(double);` | 反余弦 | cmath |
| `double asin(double);` | 反正弦 | cmath |
| `double atan(double);` | 反正切 | cmath |
| `double cos(double);` | 余弦 | cmath |
| `double cosh(double);` | 双曲余弦 | cmath |
| `double sin(double);` | 正弦 | cmath |
| `double sinh(double);` | 双曲正弦 | cmath |
| `double tan(double);` | 正切 | cmath |
| `double tanh(double);` | 双曲正切 | cmath |

## 内联函数

当成员函数定义较短时，你可以在类定义中直接给出函数定义。你只需用成员函数定义替换成员函数声明；但是，由于定义位于类定义内部，因此不需要包含类名和作用域解析运算符。例如，下面定义的类 Pair 为其两个构造函数和成员函数 get_first 提供了内联函数定义：

```
class Pair
{
    public:
    Pair( ) {}
    Pair(char first_value, char second_value)
    : first(first_value), second(second_value) {}
    char get_first()
    {
        return first;
    }
    ...
    private:
    char first;
    char second;
};
```

请注意，内联函数定义的右花括号后不需要分号，尽管在那里加上分号也不算错误。

编译器对内联函数定义的处理方式不同，因此它们通常运行效率更高，尽管会占用更多存储空间。使用内联函数时，程序中的每个函数调用都会被函数定义的编译版本替换，因此对内联函数的调用没有普通函数调用的开销。

## 重载数组索引方括号

你可以为类重载方括号 []，以便它们可以与类的对象一起使用。如果你想在赋值运算符左侧的表达式中使用 []，则运算符必须定义为返回引用，这通过在返回类型中添加 & 来表示。（这与我们讨论的重载 I/O 运算符 << 和 >> 有一些相似之处。）重载 [] 时，运算符 [] 必须是成员函数；重载的 [] 不能是友元运算符。（在这方面，[] 的重载方式与重载赋值运算符 = 类似；重载 = 在第 11 章名为“重载赋值运算符”的部分中讨论。）

例如，下面定义了一个名为 Pair 的类，其对象的行为类似于带有两个索引 1 和 2（而不是 0 和 1）的字符数组：

```
class Pair
{
public:
    Pair();
    Pair(char first_value, char second_value);
    char& operator[](int index);
private:
    char first;
    char second;
};
```

成员函数 [] 的定义可以如下所示：

```
char& Pair::operator[](int index)
{
    if (index == 1)
        return first;
    else if (index == 2)
        return second;
    else
    {
        cout << "Illegal index value.\n";
        exit(1);
    }
}
```

对象的声明和使用方式如下：

```
Pair a;
a[1] = 'A';
a[2] = 'B';
cout << a[1] << a[2] << endl;
```

请注意，在 a[1] 中，a 是调用对象，1 是成员函数 [] 的参数。

## this 指针

在为类定义成员函数时，你有时希望引用调用对象。`this` 指针是一个预定义指针，指向调用对象。例如，考虑如下类：

```
class Sample
{
public:
    ...
    void show_stuff();
    ...
private:
    int stuff;
    ...
};
```

以下两种定义成员函数 show_stuff 的方式是等价的：

```
void Sample::show_stuff()
{
    cout << stuff;
}
//Not good style, but this illustrates the this pointer:
void Sample::show_stuff()
{
    cout << (this->stuff);
}
```

请注意，`this` 不是调用对象的名称，而是指向调用对象的指针的名称。`this` 指针的值不能更改；它始终指向调用对象。

如前面示例中 `this` 使用前的注释所示，你通常不需要指针 `this`。但是，在少数情况下它很有用。

`this` 指针常用的一个地方是在重载赋值运算符 = 时。例如，考虑以下类：

> **重载赋值运算符**

```
class StringClass
{
    public:
    ...
    StringClass& operator =(const StringClass& right_side);
    ...
    private:
    char *a;//Dynamic array for a string value ended with '\0.'
};
```

以下重载赋值运算符的定义可用于链式赋值，如

```
s1 = s2 = s3;
```

这条链式赋值表示

```
s1 = (s2 = s3);
```

重载赋值运算符的定义使用 `this` 指针来返回 = 号左侧的对象（即调用对象）：

```
//This version does not work in all cases. Also see the next version.
StringClass& StringClass::operator =(const StringClass& right_side)
{
    delete [] a;
    a = new char[strlen(right_side.a) + 1];
    strcpy(a, right_side.a);
    return *this;
}
```

上述定义在一种情况下存在问题：如果同一对象同时出现在赋值运算符的两侧（如 s==s;），则数组成员将被删除。为避免此问题，你可以使用 `this` 指针来测试这种特殊情况，如下所示：

```
//Final version with bug fixed:
StringClass& StringClass::operator =(
    const StringClass& right_side)
{
    if (this == &right_side)
    {
        return *this;
    }
    else
    {
        delete [] a;
        a = new char[strlen(right_side.a) + 1];
        strcpy(a, right_side.a);
        return *this;
    }
}
```

