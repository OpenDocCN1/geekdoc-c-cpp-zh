

你可以这样创建内置类的向量：

```
vector<string> stringVector(10, "hello");
```

用户定义的类也可以用作向量元素：

```
class Element
{
public:
    Element() {}
    virtual ~Element() = default;
    ...
};
vector<Element> elementVector;
```

向量可以用包含初始元素的 initializer_list 构造：

```
vector<int> intVector({ 1, 2, 3, 4, 5, 6 });
```

initializer_list 也可用于所谓的统一初始化，如第 1 章所述。统一初始化适用于大多数标准库容器。下面是一个示例：

```
vector<int> intVector1 = { 1, 2, 3, 4, 5, 6 };
vector<int> intVector2{ 1, 2, 3, 4, 5, 6 };
```

你也可以在堆上分配向量。

```
auto elementVector = make_unique<vector<Element>>(10);
```

## 复制和赋值向量

向量存储对象的副本，其析构函数会为每个对象调用析构函数。向量类的拷贝构造函数和赋值运算符会对向量中所有元素执行深拷贝。因此，为了效率，你应该通过引用或 const 引用将向量传递给函数和方法。有关编写接受模板实例化作为参数的函数的详细信息，请参阅第 12 章。

除了正常的复制和赋值外，向量还提供一个 assign() 方法，它会移除所有当前元素并添加任意数量的新元素。如果你想重用向量，此方法很有用。下面是一个简单示例。intVector 被创建为带有默认值零的十个元素。然后使用 assign() 移除所有十个元素，并用五个值为 100 的元素替换它们。

```
vector<int> intVector(10);
// Other code ...
intVector.assign(5, 100);
```

assign() 也可以像下面这样接受一个 initializer_list。intVector 现在有四个给定值的元素。

```
intVector.assign({ 1, 2, 3, 4 });
```

向量还提供一个 swap() 方法，允许你在常数时间内交换两个向量的内容。下面是一个简单示例：

```
vector<int> vectorOne(10);
vector<int> vectorTwo(5, 100);
vectorOne.swap(vectorTwo);
// vectorOne now has 5 elements with the value 100.
// vectorTwo now has 10 elements with the value 0.
```

## 比较向量

标准库为向量提供了通常的六个重载比较运算符：==、!=、<、>、<=、>=。如果两个向量具有相同数量的元素，并且两个向量中所有对应元素相互相等，则它们相等。两个向量按字典顺序比较，也就是说，如果第一个向量中从 0 到 i-1 的所有元素都等于第二个向量中从 0 到 i-1 的元素，但第一个向量中的第 i 个元素小于第二个向量中的第 i 个元素，则第一个向量“小于”第二个向量，其中 i 必须在 0 ... n 范围内，且 n 必须小于两个向量中较小者的 size()。

> **注意** 使用 operator== 或 operator!= 比较两个向量要求各个元素可使用 operators== 进行比较。使用 operator<、operator>、operator<= 或 operator>= 比较两个向量要求各个元素可使用 operator< 进行比较。如果你打算将自定义类的对象存储在向量中，请确保编写这些运算符。

下面是一个比较 int 向量的简单程序示例：

```
vector<int> vectorOne(10);
vector<int> vectorTwo(10);

if (vectorOne == vectorTwo) {
    cout << "equal!" << endl;
} else {
    cout << "not equal!" << endl;
}

vectorOne[3] = 50;

if (vectorOne < vectorTwo) {
    cout << "vectorOne is less than vectorTwo" << endl;
} else {
    cout << "vectorOne is not less than vectorTwo" << endl;
}
```

程序的输出如下：

```
equal!
vectorOne is not less than vectorTwo
```

## vector 迭代器

本章开头关于“迭代器”的部分解释了容器迭代器的概念。讨论可能有点抽象，因此直接查看代码示例会有所帮助。下面是之前测试分数归一化程序的最后一个 for 循环，使用迭代器而不是基于范围的 for 循环：

```
for (vector<double>::iterator iter = begin(doubleVector);
     iter != end(doubleVector); ++iter) {
        *iter /= max;
        cout << *iter << " ";
    }
```

首先，看看 for 循环的初始化语句：

```
vector<double>::iterator iter = begin(doubleVector);
```

请记住，每个容器都定义一个名为 iterator 的类型来表示该类型容器的迭代器。begin() 返回该类型的迭代器，指向容器中的第一个元素。因此，初始化语句在变量 iter 中获得一个指向 doubleVector 第一个元素的迭代器。接下来，看看 for 循环的比较：

```
iter != end(doubleVector);
```

此语句仅检查迭代器是否已超过向量中元素序列的末尾。当到达该点时，循环终止。递增语句 ++iter 将迭代器递增以指向向量中的下一个元素。

> **注意** 尽可能使用前递增而不是后递增，因为前递增至少同样高效，通常更高效。`iter++` 必须返回一个新的迭代器对象，而 `++iter` 可以简单地返回对 `iter` 的引用。有关实现 `operator++` 两个版本的详细信息，请参见第 15 章。

for 循环体包含以下两行：

```
*iter /= max;
cout << *iter << " ";
```

如你所见，你的代码既可以访问也可以修改其迭代的元素。第一行使用 * 解引用 iter 以获取其引用的元素，并为该元素赋值。第二行再次解引用 iter，但这次仅用于将元素流式传输到 cout。

前面使用迭代器的 for 循环代码可以使用 auto 关键字简化：

```
for (auto iter = begin(doubleVector);
     iter != end(doubleVector); ++iter) {
        *iter /= max;
        cout << *iter << " ";
    }
```

使用 auto 时，编译器会根据初始化器右侧自动推断变量 iter 的类型，在此例中即 begin() 调用的结果。

## 访问对象元素的字段

如果容器的元素是对象，你可以在迭代器上使用 -> 运算符来调用这些对象的方法或访问其数据成员。例如，下面的程序创建一个包含十个字符串的向量，然后遍历所有字符串，向每个字符串追加一个新字符串：

```
vector<string> stringVector(10, "hello!");
for (auto it = begin(stringVector); it != end(stringVector); ++it) {
    it->append("* there!");
}
```

通常，使用基于范围的 for 循环会产生更优雅的代码，如本示例所示：

```
vector<string> stringVector(10, "hello!");
for (auto& str : stringVector) {
    str.append("* there!");
}
```

## const_iterator

普通迭代器是读/写的。但是，如果你在 const 对象上调用 begin() 或 end()，或者调用 cbegin() 或 cend()，你将得到一个 const_iterator。const_iterator 是只读的；你不能修改其引用的元素。迭代器始终可以转换为 const_iterator，因此编写类似下面的代码始终是安全的：

```
vector<type>::const_iterator it = begin(myVector);
```

但是，const_iterator 不能转换为迭代器。如果 myVector 是 const，以下行无法编译：

```
vector<type>::iterator it = begin(myVector);
```

> **注意** 如果你不需要修改向量的元素，应该使用 const_iterator。这条规则使得更容易保证代码的正确性，并有助于编译器进行更好的优化。

使用 auto 关键字时，使用 const_iterators 看起来有点不同。假设你编写以下代码：

```
vector<string> stringVector(10, "hello!");
for (auto iter = begin(stringVector); iter != end(stringVector); ++iter) {
    cout << *iter << endl;
}
```

由于 auto 关键字，编译器会自动推断 iter 变量的类型，并将其设为普通迭代器，因为 stringVector 不是 const。如果你想要只读

