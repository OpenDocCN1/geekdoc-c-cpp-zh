

```cpp
static_assert(std::is_arithmetic<T>::value,
              "Type parameter for average() must be arithmetic.");
T sum {};
for_each(cbegin(vec), cend(vec),
         [&sum](const T& value) { sum += value; });
return sum / vec.size();
}

// Template function to set a vector to values beginning with start
// and incremented by increment
template<class T> void setValues(vector<T>& vec, T start, T increment)
{
    static_assert(std::is_arithmetic<T>::value,
                  "Type parameter for setValues() must be arithmetic.");
    T current {start};
    generate(begin(vec), end(vec),
             [increment, &current]() {
                 T result {current};
                 current += increment;
                 return result;
             });
}

// Template function to set a vector to random values between min and max
template<class T> void randomValues(vector<T>& vec, T min_value, T max_value)
{
    static_assert(std::is_arithmetic<T>::value,
                  "Type parameter for randomValues() must be arithmetic.");
    random_device engine; // Random number source
    auto max_rand = engine.max(); // Maximum random value
    auto min_rand = engine.min(); // Minimum random value
    generate(begin(vec), end(vec),
             [&engine, max_rand, min_rand, min_value, max_value]
             { return static_cast<T>(static_cast<double>(engine()) /
                 max_rand * (max_value - min_value) + min_value); });
}

// Template function to list the values in a vector
template<class T> void listVector(const vector<T>& vec)
{
    int count {}; // Used to control outputs per line
    const int valuesPerLine {5};
    for_each(cbegin(vec), cend(vec),
             [&count, valuesPerLine](const T& n) {
                 cout << setw(10) << n << " ";
                 if (++count % valuesPerLine == 0)
                     cout << endl;
             });
}

int main()
{
    vector<int> integerData(50);
    randomValues(integerData, 1, 10); // Set random integer values
    cout << "Vector contains random integers:" << endl;
    listVector(integerData);
    cout << "Average value is " << average(integerData) << endl;
    vector<double> realData(20);
    setValues(realData, 5.0, 2.5); // Set real values starting at 5.0
    cout << "\nVector contains real values:" << endl;
    listVector(realData);
    cout << "Average value is " << average(realData) << endl;
    vector<double> randomData(20);
    randomValues(randomData, 5.0, 25.0); // Set random values from 5.0 to 25
    cout << "\nVector contains random values:" << endl;
    listVector(randomData);
    cout << "Average value is " << average(randomData) << endl;
}
```

这个示例生成的输出类似于以下内容：

向量包含随机整数：
2 9 9 2 8
7 4 1 9 9
7 3 3 2 4
3 9 2 7 1
4 6 6 8 8
9 6 2 8 2
9 3 1 5 8
1 2 5 7 1
4 2 8 4 2
5 2 5 9 8
平均值为 5
向量包含实数值：
5 7.5 10 12.5 15
17.5 20 22.5 25 27.5
30 32.5 35 37.5 40
42.5 45 47.5 50 52.5
平均值为 28.75
向量包含随机实数值：
6.37904 19.0177 16.8027 10.6446 17.174
12.1957 24.9999 10.8728 23.6502 16.9032
16.7498 11.7784 17.3076 11.2226 15.8428
8.52583 5.54059 10.3581 23.161 22.7069
平均值为 15.0917

由于示例使用了随机数生成，这些值可能会有所不同。

## 工作原理

有四个函数模板在操作向量的函数实现中使用了 Lambda 表达式。第一个是 average()，它通过将以下 Lambda 表达式作为 for_each() 函数的最后一个参数来计算向量中元素的平均值：

```cpp
[&sum](const T& value) { sum += value; }
```

在 average() 中定义的 sum 变量在 Lambda 中通过引用访问，以累加所有元素的总和。传递给 Lambda 的参数是 value，它是 T 类型的引用，因此 Lambda 会自动处理向量中的任何元素类型。静态断言确保模板类型参数是算术类型。

下一个函数模板是 setValues()。它按顺序设置向量的元素，第一个元素设置为 start，下一个设置为 start+increment，再下一个设置为 start+2*increment，依此类推。因此，该函数将向量元素设置为任何一组等间距值。该函数调用在 algorithm 头文件中定义的 generate() 函数。这将由前两个迭代器参数定义的一组元素设置为你指定为第三个参数的函数对象返回的值。在此例中，第三个参数是以下 Lambda 表达式：

```cpp
[increment, &current]() {
    T result {current};
    current += increment;
    return result;
}
```

该 Lambda 不接受任何参数，但它按值访问 increment，按引用访问 current，后者用于存储要设置的下一个值。这个 Lambda 的副作用是，当 generate() 完成时，current 会被更新。以下 Lambda 表达式类似，但没有副作用：

```cpp
[=]() mutable {
    T result {current};
    current += increment;
    return result;
}
```

第三个函数模板是 randomValues()，它将适当类型的随机值存储在向量的元素中。这些值将在 min 到 max 的范围内，即函数的第二个和第三个参数。这使用 random 头文件中的 std::random_device 函数对象来生成随机数。std::random_device 的 min() 和 max() 成员函数返回它生成的最小值和最大值。random 头文件提供了广泛的随机数生成器，超出了本书的范围，但我鼓励你在需要任何类型的随机数生成器时探索它。

randomValues() 函数调用 generate() 将由以下 Lambda 表达式生成的值存储在向量中：

```cpp
[&engine, max_rand, min_rand, min_value, max_value] {
    return static_cast<T>(static_cast<double>(engine()) /
        max_rand * (max_value - min_value) + min_value);
}
```

engine 函数对象在外部作用域中创建，同时还有 max_rand 和 min_rand 的值。Lambda 表达式访问的四个外部作用域变量在捕获子句中标识。只有 engine 是通过引用访问的；其他三个是通过值访问的。Lambda 中的算术表达式将 engine() 生成的随机值缩放到 min_value 到 max_value 的范围。

最后一个模板函数是 listVector()，它输出向量中元素的值，每行的值数量由 valuesPerLine 指定。它使用以下 Lambda 作为 for_each() 函数的参数来实现此功能：

```cpp
[&count, valuesPerLine](const T& n) {
    cout << setw(10) << n << " ";
    if (++count % valuesPerLine == 0)
        cout << endl;
}
```

捕获子句按引用捕获在 listVector() 函数中定义的 count 变量，并用于记录处理的值的数量。valuesPerLine 按值捕获。参数是 T 的 const 引用，因此可以处理任何元素类型。Lambda 的主体输出当前元素 n 的值，if 语句确保在每第五个值之后，向 cout 写入一个换行符。setw() 操纵符确保值在输出中以宽度为 10 个字符的字段呈现，因此我们得到整齐的输出列。

你创建一个存储 50 个整数的向量，并调用 randomValues() 将元素设置为 1 到 10 之间的随机值：

```cpp
vector<int> integerData(50);
randomValues(integerData, 1, 10); // Set random integer values
cout << "Vector contains random integers: " << endl;
listVector(integerData);
cout << "Average value is " << average(integerData) << endl;
```

对 listVector() 的调用按你所见的方式输出值，每行五个。最后一条语句调用 average() 模板函数来计算向量中值的平均值。在所有三个模板函数中，类型是从传递的 vector<int> 参数推断出来的，这也决定了每个函数所使用的 Lambda 中的类型。

main() 中的下一段代码是：

```cpp
vector<double> realData(20);
setValues(realData, 5.0, 2.5); // Set real values starting at 5.0
cout << "\nVector contains real values:" << endl;
listVector(realData);
cout << "Average value is " << average(realData) << endl;
```

这个向量存储 double 类型的值，其元素使用 setValues() 设置，该函数通过从初始值递增来创建一个序列。

最后一段代码在向量中存储随机实数值：

```cpp
vector<double> randomData(20);
randomValues(randomData, 5.0, 25.0); // Set random values from 5.0 to 25
cout << "\nVector contains random values: " << endl;
listVector(randomData);
cout << "Average value is " << average(randomData) << endl;
```

输出显示一切按预期工作。

## 命名 Lambda 表达式

你可以将无状态 Lambda（即不引用外部作用域中任何内容的 Lambda）赋给一个函数指针变量，从而为 Lambda 命名。然后你可以使用函数指针随意调用该 Lambda 多次。例如：

```cpp
auto sum = [] (int a, int b) { return a + b; };
```

函数指针 sum 指向 Lambda 表达式，因此你可以随意使用它多次：

```cpp
std::cout << "5 + 10 equals " << sum(5, 10) << std::endl;
std::cout << "15 + 16 equals " << sum(15, 16) << std::endl;
```

