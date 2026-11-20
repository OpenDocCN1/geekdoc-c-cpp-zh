

```cpp
++count;
continue;
}
```

count 变量记录重复单词的数量，因此它始终至少为 1。循环结束时，当单词及其计数被写出时，count 会被设置为 0。这充当新单词计数开始的指示器，因此当 count 为 0 时，第一个 if 语句将其设置为 1；否则，它保持当前值不变。

第二个 if 语句检查下一个单词是否与当前单词相同，如果是，则 count 加 1 并跳过当前循环迭代的其余部分。此机制在 count 中累积单词重复的次数。循环条件还检查索引 i 是否小于 words-2，因为我们不希望在当前单词是数组中的最后一个单词时检查下一个单词。因此，只有在下一个单词不同，或当前单词是数组中的最后一个单词时，才会输出单词及其计数。

for 循环的最后一步是输出单词及其计数：

```cpp
cout << setiosflags(ios::left)        // Output word left-justified
     << setw(maxwidth+2) << words[i] // and word count right-justified
     << resetiosflags(ios::right)
     << setw(5) << count << endl;
count = 0;
```

输出语句将单词左对齐到比最长单词宽两个字符的字段宽度中。计数将右对齐到宽度为五的字段中。

## C++/CLI 编程

虽然可以以与原生 C++ 类相同的方式在引用类中定义析构函数，但大多数时候并非必要。不过，我将在下一章中再次讨论引用类的析构函数。你也可以为引用类的句柄调用 delete，但同样，这通常不是必需的，因为垃圾回收器会自动删除不需要的对象。

C++/CLI 类支持运算符重载，但与原生类中的运算符重载存在一些你需要了解的差异。你已经听说过其中一些差异。你可能记得，不能在值类中重载赋值运算符，因为将一个值类对象赋给同一类型的另一个对象的过程已经定义为按成员复制，且你无法更改这一点。我还提到过，与原生类不同，ref 类没有默认赋值运算符——如果你希望赋值运算符能与你的 ref 类对象一起使用，则必须实现相应的函数。与原生 C++ 类的另一个不同之处在于，C++/CLI 类中实现运算符重载的函数既可以是类的静态成员，也可以是实例成员。这意味着，除了你在原生 C++ 中看到的作为具有一个参数的实例函数或具有两个参数的非成员函数的运算符函数之外，你还可以使用带有两个参数的静态成员函数在 C++/CLI 类中实现二元运算符。同样，在 C++/CLI 中，你还可以将前置一元运算符实现为没有参数的静态成员函数。最后，虽然在原生 C++ 中可以重载 new 运算符，但在 C++/CLI 类中不能重载 gcnew 运算符。

让我们来看一些具体细节，从值类开始。

### 在值类中重载运算符

让我们定义一个表示英尺和英寸长度的类，并以此为基础演示如何为值类实现运算符重载。加法似乎是一个不错的起点，因此这里是带有加法运算符函数的 Length 类：

```cpp
value class Length
{
private:
    int feet;        // Feet component
    int inches;      // Inches component

public:
    static initonly int inchesPerFoot = 12;

    // Constructor
    Length(int ft, int ins) : feet(ft), inches(ins) { }

    // A length as a string
    virtual String^ ToString() override
    {
        return feet.ToString() + (1 == feet ? L" foot " : L" feet ") +
               inches + (1 == inches ? L" inch" : L" inches");
    }

    // Addition operator
    Length operator+(Length len)
    {
        int inchTotal = inches+len.inches+inchesPerFoot*(feet+len.feet);
        return Length(inchTotal/inchesPerFoot, inchTotal%inchesPerFoot);
    }
};
```

常量 inchesPerFoot 是静态的，因此它将直接可用于类的静态和非静态函数成员。将 inchesPerFoot 声明为 initonly 表示它不能被修改，因此它可以是类的公共成员。该类定义了一个 ToString() 函数重写，因此你可以使用 Console::WriteLine() 函数将 Length 对象写入命令行。operator+() 函数的实现非常简单。该函数返回一个新的 Length 对象，该对象由当前对象和参数 len 的英尺和英寸组件组合而成。计算是通过将两个长度组合为英寸，然后根据组合后的英寸值计算新对象的 Length 类构造函数参数来完成的。

以下代码片段将演示新的加法运算符函数：

```cpp
Length len1 = Length(6, 9);
Length len2 = Length(7, 8);
Console::WriteLine(L"{0} plus {1} is {2}", len1, len2, len1+len2);
```

WriteLine() 函数的最后一个参数是两个 Length 对象的和，因此这将调用 operator+() 函数。结果将是一个新的 Length 对象，编译器会安排为其调用 ToString() 函数，因此最后一条语句实际上如下：

```cpp
Console::WriteLine(L"{0} plus {1} is {2}", len1, len2,
                   len1.operator+(len2).ToString());
```

执行该代码片段将产生以下输出：

```
6 feet 9 inches plus 7 feet 8 inches is 14 feet 5 inches
```

当然，你可以将 operator*() 函数定义为 Length 类的静态成员，如下所示：

```cpp
static Length operator*(Length len1, Length len2)
{
    int inchTotal = len1.inches+len2.inches+inchesPerFoot*(len1.feet+len2.feet);
    return Length(inchTotal/inchesPerFoot, inchTotal%inchesPerFoot);
}
```

参数是要相加以生成新 Length 对象的两个 Length 对象。由于这是类的静态成员，operator*() 函数有充分权限访问作为参数传递的两个 Length 对象的私有成员 feet 和 inches。C++/CLI 类中不允许友元函数，且外部函数无法访问类的私有成员，因此你没有其他实现加法运算符的可能性。

由于你不是处理由两个 Length 对象相乘得到的面积，因此只提供将 Length 对象与数值相乘才有意义。你可以将乘法运算符重载实现为类的静态成员，但让我们在类外部定义该函数。类将如下所示：

```cpp
value class Length
{
private:
    int feet;
    int inches;

public:
    static initonly int inchesPerFoot = 12;

    // Constructor
    Length(int ft, int ins) : feet(ft), inches(ins) { }

    // A length as a string
    virtual String^ ToString() override
    {
        return feet.ToString() + (1 == feet ? L" foot " : L" feet ") +
               inches + (1 == inches ? L" inch" : L" inches");
    }

    // Addition operator
    Length operator+(Length len)
    {
        int inchTotal = inches+len.inches+inchesPerFoot*(feet+len.feet);
        return Length(inchTotal/inchesPerFoot, inchTotal%inchesPerFoot);
    }

    static Length operator*(double x, Length len); // Pre-multiply by a double value
    static Length operator*(Length len, double x); // Post-multiply by a double value
};
```

类中的新函数声明提供了用于将 Length 对象与 double 类型的值进行前乘和后乘的重载 * 运算符函数。类外部用于前乘的 operator*() 函数定义如下：

```cpp
Length Length::operator *(double x, Length len)
{
    int ins = safe_cast<int>(x*len.inches + x*len.feet*inchesPerFoot);
    return Length(ins/12, ins %12);
}
```

后乘版本现在可以基于此实现：

```cpp
Length Length::operator *(Length len, double x)
{
    return operator*(x, len);
}
```

这只是用参数反转的方式调用前乘版本。你可以使用以下代码片段来演练这些函数：

```cpp
double factor = 2.5;
Console::WriteLine(L"{0} times {1} is {2}", factor, len2, factor*len2);
Console::WriteLine(L"{1} times {0} is {2}", factor, len2, len2*factor);
```

该代码片段的两行输出都应反映相同的乘法结果——19 英尺 2 英寸。参数表达式 factor*len2 等效于：

```
Length::operator*(factor, len2).ToString()
```

调用静态 operator*() 函数的结果是一个新的 Length 对象，并为其调用 ToString() 函数以生成 WriteLine() 函数的参数。表达式 len2*factor 类似，但调用的是参数反转的 operator*() 函数。虽然 operator*() 函数是为处理 double 类型的乘数而编写的，但它们也适用于整数。当你在类似 12*(len1+len2) 的表达式中使用整数值时，编译器会自动将其提升为 double 类型。

