

## DISPLAY 11.13 按值传递的指针参数（第 2 部分，共 2 部分）

### 示例对话

```
Before call to function *p == 77
Inside function call *temp == 99
After call to function *p == 99
```

情况在 Display 11.14 中有图示。尽管示例对话可能让人觉得 p 被改变了，但函数调用 sneaky 并未改变 p 的值。指针 p 关联两个东西：p 的指针值以及 p 所指位置存储的值。现在，p 的值是一个指针（即内存地址）。在调用 sneaky 时，变量 p 包含相同的指针值（即相同的内存地址）。调用 sneaky 改变了 p 所指向变量的值，但并未改变 p 本身的值。

如果参数类型是包含指针类型成员变量的类或结构体类型，则按值传递该类类型的参数时，也可能发生同样的令人惊讶的变化。然而，对于类类型，你可以通过定义拷贝构造函数来避免（并控制）这些意外变化，如下一小节所述。

## 拷贝构造函数

拷贝构造函数是具有一个与类相同类型的参数的构造函数。该参数必须是按引用传递的参数，且通常前面带有 const 参数修饰符，因此它是一个常量参数。在其他所有方面，拷贝构造函数的定义方式与其他构造函数相同，并且可以像其他构造函数一样使用。

## DISPLAY 11.14 函数调用 sneaky(p):

- 1. 调用 sneaky 之前：
  - p [box] --> 77 [box]

- 2. 将 p 的值代入 temp：
  - p [box] --> 77 [box]
  - temp [box] --> 77 [box]

- 3. 对 *temp 所做的更改：
  - p [box] --> 99 [box]
  - temp [box] --> 99 [box]

- 4. 调用 sneaky 之后：
  - p [box] --> 99 [box]

在声明对象时调用

例如，使用 Display 11.11 中定义的类 StringVar 的程序可能包含以下内容：

```cpp
StringVar Line(20), motto("Constructors can help.");
cout << "Enter a string of length 20 or less:\n";
Line.input_line(cin);
StringVar temp(Line); //Initialized by the copy constructor.
```

用于初始化每个 StringVar 类型对象的构造函数由对象名称后括号中给出的参数类型决定。对象 Line 由具有一个 int 类型参数的构造函数初始化；对象 motto 由具有一个 const char [] 类型参数的构造函数初始化。同样，对象 temp 由具有一个 const StringVar& 类型参数的构造函数初始化。以这种方式使用时，拷贝构造函数就像任何其他构造函数一样被使用。

拷贝构造函数应定义为使被初始化的对象成为其参数的完整、独立副本。因此，在声明

```cpp
StringVar temp(Line);
```

中，成员变量 temp.value 并不会简单地设置为与 line.value 相同的值；那样会产生两个指向同一动态数组的指针。拷贝构造函数的定义如 Display 11.12 所示。请注意，在拷贝构造函数的定义中，会创建一个新的动态数组，并将一个动态数组的内容复制到另一个动态数组。因此，在前面的声明中，temp 被初始化为其字符串值等于 line 的字符串值，但 temp 拥有一个独立的动态数组。因此，对 temp 所做的任何更改都不会影响 line。

如你所见，拷贝构造函数可以像任何其他构造函数一样使用。在某些其他情况下，拷贝构造函数也会被自动调用。大致而言，每当 C++ 需要复制一个对象时，它都会自动调用拷贝构造函数。特别是，拷贝构造函数会在三种情况下自动调用：(1) 当类对象被声明并由同一类型的另一个对象初始化时，(2) 当函数返回类类型的值时，以及 (3) 每当类类型的参数被“代入”给按值传递的参数时。在这种情况下，拷贝构造函数定义了“代入”的含义。

### 按值传递的参数

### 为什么需要拷贝构造函数

为了了解为什么需要拷贝构造函数，让我们看看如果不为类 StringVar 定义拷贝构造函数会发生什么。假设我们没有在类 StringVar 的定义中包含拷贝构造函数，并且假设我们在函数定义中使用了按值传递的参数，例如：

```cpp
void show_string(StringVar the_string)
{
    cout << "The string is: "
         << the_string << endl;
}
```

请考虑以下包含函数调用的代码：

```
StringVar greeting("Hello");
showString(greeting);
cout << "After call: " << greeting << endl;
```

假设没有拷贝构造函数，情况如下。执行函数调用时，greeting 的值被复制到局部变量 the_string，因此 the_string.value 被设置为等于 greeting.value。但这些是指针变量，因此在函数调用期间，the_string.value 和 greeting.value 指向同一动态数组，如下所示：

![](img/c90b04008604404dac5baf37159858ca_708_0.png)

当函数调用结束时，会调用 StringVar 的析构函数，将 the_string 使用的内存返回到自由存储区。析构函数的定义包含以下语句：

```
delete [] value;
```

由于析构函数是针对对象 the_string 调用的，此语句等价于：

```
delete [] the_string.value;
```

这使得图示变为如下所示：

![](img/c90b04008604404dac5baf37159858ca_708_1.png)

由于 greeting.value 和 the_string.value 指向同一动态数组，删除 the_string.value 等同于删除 greeting.value。因此，当程序到达以下语句时，greeting.value 是未定义的：

```
cout << "After call: " << greeting << endl;
```

因此，此 cout 语句是未定义的。cout 语句可能碰巧给你想要的输出，但迟早 greeting.value 未定义这一事实会产生问题。一个主要问题是，当对象 greeting 是某个函数中的局部变量时。在这种情况下，函数调用结束时，析构函数将以 greeting.value 被调用。该析构函数调用将等价于

```
delete [] greeting.value;
```

但是，正如我们刚才看到的，greeting.value 指向的动态数组已经被删除过一次，现在系统正试图再次删除它。两次调用 delete 来删除同一动态数组（或其他使用 new 创建的变量）可能会产生严重的系统错误，导致程序崩溃。

如果没有拷贝构造函数，就会发生上述情况。幸运的是，我们在类 StringVar 的定义中包含了拷贝构造函数，因此在执行以下函数调用时会自动调用拷贝构造函数：

```
StringVar greeting("Hello");
show_string(greeting);
```

拷贝构造函数定义了将参数 greeting “代入”给按值传递参数 the_string 的含义，因此现在的图示如下所示：

![](img/c90b04008604404dac5baf37159858ca_709_0.png)

因此，对 the_string.value 所做的任何更改都不会影响参数 greeting，并且析构函数没有问题。如果先为 the_string 调用析构函数，再为 greeting 调用析构函数，每次析构函数调用都会删除不同的动态数组。

### 返回值

当函数返回类类型的值时，拷贝构造函数会被自动调用以返回 return 语句指定的值。如果没有拷贝构造函数，则会发生与我们为值参数描述的类似问题。

### 何时需要拷贝构造函数

如果类定义涉及指针和使用 new 运算符动态分配的内存，则需要包含拷贝构造函数。不涉及指针或动态分配内存的类不需要拷贝构造函数。

### 赋值语句

与你可能预期的相反，使用赋值运算符将一个对象设置为等于另一个对象时，不会调用拷贝构造函数。2 但是，如果你不喜欢默认赋值运算符的行为，可以按照“重载赋值运算符”小节中描述的方式重新定义赋值运算符。

