

## 拷贝构造函数

拷贝构造函数是具有一个按引用传递参数的构造函数，该参数的类型与类相同。参数必须是按引用传递参数。通常，参数也是常量参数，即由 `const` 参数修饰符修饰。当函数返回类类型的值时，类的拷贝构造函数会自动被调用。当将参数“传入”到类类型的按值传递参数时，拷贝构造函数也会自动被调用。拷贝构造函数也可以像其他构造函数一样使用。任何使用指针和 `new` 运算符的类都应该有拷贝构造函数。

## 三大件

拷贝构造函数、`=` 运算符和析构函数被称为 **三大件**，因为专家说，如果你需要定义其中任何一个，那么你就需要定义全部三个。如果其中任何一个缺失，编译器会创建它，但它可能不会按你想要的方式运行。所以最好自己定义它们。编译器为你生成的拷贝构造函数和重载的 `=` 运算符，如果所有成员变量都是预定义类型（如 `int` 和 `double`），则工作正常，但对于具有类或指针成员变量的类，它们可能表现不当。对于任何使用指针和 `new` 运算符的类，最安全的做法是定义自己的拷贝构造函数、重载的 `=` 和析构函数。

### = 必须是成员

## 自测练习

- 23. 如果一个类名为 MyClass 且它有一个构造函数，那么构造函数叫什么名字？如果 MyClass 有一个析构函数，那么析构函数叫什么名字？

- 24. 假设你将 Display 11.12 中的析构函数定义更改为以下内容。那么 Display 11.11 中的示例对话将如何变化？

```
StringVar::StringVar()
{
    cout << endl
         << "Good-bye cruel world! The short life of\n"
         << "this dynamic array is about to end.\n";
    delete [] value;
}
```

- 25. 以下是类 StringVar 的拷贝构造函数定义的第一行。标识符 StringVar 出现了三次，每次含义略有不同。在每种情况下它分别是什么意思？

```
StringVar::StringVar(const StringVar& string_object)
```

- 26. 回答关于析构函数的以下问题。

  - a. 什么是析构函数，它的名称必须是什么？
  - b. 析构函数何时被调用？
  - c. 析构函数实际做什么？
  - d. 析构函数应该做什么？

## 重载赋值运算符

![](img/c90b04008604404dac5baf37159858ca_711_0.png)

假设 string1 和 string2 声明如下：

```
StringVar string1(10), string2(20);
```

类 StringVar 在 Displays 11.11 和 11.12 中定义过。如果 string2 以某种方式已被赋值，那么以下赋值语句是定义好的，但其含义可能不是你所希望的：

```
string1 = string2;
```

像往常一样，这个预定义版本的赋值语句将 string2 的每个成员变量的值复制到 string1 的对应成员变量中，因此 string1.max_length 的值被更改为与 string2.max_length 相同，string1.value 的值被更改为与 string2.value 相同。但这可能会对 string1 造成问题，甚至可能对 string2 造成问题。

成员变量 string1.value 包含一个指针，赋值语句将指针设置为与 string2.value 相同的值。因此，string1.value 和 string2.value 都指向内存中的同一位置。如果你更改 string1 中的字符串值，那么你也会更改 string2 中的字符串值。如果你更改 string2 中的字符串值，你会更改 string1 中的字符串值。

简而言之，预定义的赋值语句并不执行我们希望赋值语句对 StringVar 类型对象所做的操作。在类 StringVar 中使用赋值运算符的预定义版本只会引起问题。解决此问题的方法是重载赋值运算符 =，使其对 StringVar 类的对象执行我们想要的操作。

赋值运算符不能像我们重载其他运算符（例如 << 和 +）那样重载。当你重载赋值运算符时，它必须是类的成员；它不能是类的友元。要向类 StringVar 添加重载的赋值运算符，应将 StringVar 的定义更改为以下内容：

```
class StringVar
{
public:
    void operator =(const StringVar& right_side);
    //Overloads the assignment operator = to copy a string
    //from one object to another.
    //The rest of the definition of the class can be the same as in
    //Display 11.11.
}
```

然后，赋值运算符的使用方式与你一贯使用赋值运算符的方式相同。例如，考虑以下内容：

```
string1 = string2;
```

在此调用中，string1 是调用对象，string2 是成员 operator= 的参数。

赋值运算符的定义可以如下：

```
//The following is acceptable, but
//we will give a better definition:
void StringVar::operator =(const StringVar& right_side)
{
    int new_length = strlen(right_side.value);
    if ((new_length) > max_length)
        new_length = max_length;
    for (int i = 0; i < new_length; i++)
        value[i] = right_side.value[i];
    value[new_length] = '\0';
}
```

请注意，会检查赋值运算符右侧对象中的字符串长度。如果它太长，无法放入赋值运算符左侧的对象（即调用对象），则只会将尽可能多的字符复制到接收字符串的对象中。但假设你不希望在复制过程中丢失任何字符。为了容纳所有字符，你可以为赋值运算符左侧的对象创建一个新的、更大的动态数组。你可以尝试将赋值运算符重新定义如下：

```
//This version has a bug:
void StringVar::operator =(const StringVar& right_side)
{
    delete [] value;
    int new_length = strlen(right_side.value);
    max_length = new_length;
    value = new char[max_length + 1];
    for (int i = 0; i < max_length; i++)
        value[i] = right_side.value[i];
    value[new_length] = '\0';
}
```

当在赋值运算符两侧都是同一个对象的情况下使用此版本时，会出现问题，例如：

```
my_string = my_string;
```

执行此赋值时，首先执行的语句是

```
delete [] value;
```

但调用对象是 my_string，因此这意味着

```
delete [] my_string.value;
```

所以，my_string 中的字符串值被删除，指针 my_string.value 变为未定义。赋值运算符已损坏对象 my_string，此次程序运行可能已被破坏。

修复此错误的一种方法是首先检查赋值运算符左侧对象的动态数组成员中是否有足够空间，并且仅在需要额外空间时才删除数组。我们对重载赋值运算符的最终定义正是执行了这样的检查：

```
//This is our final version:
void StringVar::operator = (const StringVar& right_side)
{
    int new_length = strlen(right_side.value);
    if (new_length > max_length)
    {
        delete [] value;
        max_length = new_length;
        value = new char[max_length + 1];
    }
    for (int i = 0; i < new_length; i++)
        value[i] = right_side.value[i];
    value[new_length] = '\0';
}
```

对于许多类，当赋值运算符两侧都是同一个对象时，重载赋值运算符的明显定义无法正确工作。你应始终检查这种情况，并小心编写重载赋值运算符的定义，使其在这种情况下也能正常工作。

## 自测练习

- 27. a. 仔细解释为什么当数据仅由内置类型组成时，不需要重载赋值运算符。

  - b. 对拷贝构造函数也同理。

  - c. 对析构函数也同理。

