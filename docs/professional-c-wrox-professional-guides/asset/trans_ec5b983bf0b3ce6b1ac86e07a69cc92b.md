

你可以声明一个指针并将其初始化为空指针。然后你可以解引用此指针，并将其作为引用参数传递给 `refcall()`，如下面的代码所示。这段代码可以编译，但在尝试执行时会崩溃。

```cpp
int main()
{
    int* ptr = nullptr;
    refcall(*ptr);
    return 0;
}
```

大多数情况下，你可以使用引用代替指针。对对象的引用甚至以与对象指针相同的方式支持多态。唯一需要使用指针的情况是当你需要改变它所指向的位置时。请记住，你不能改变引用所引用的变量。例如，当你动态分配内存时，需要将结果存储在指针中而不是引用中。

区分参数和返回类型中指针与引用适当使用的另一种方法是考虑谁拥有内存。如果接收变量的代码负责释放与对象关联的内存，它必须接收对象的指针。如果接收变量的代码不应释放内存，它应该接收引用。

![](img/54b594caaf7430c479dc1b5dd490a4e6_305_0.png)

严格应用此规则可能会导致一些不熟悉的语法。考虑一个将 int 数组拆分为两个数组的函数：一个是偶数数组，一个是奇数数组。该函数不知道源数组中有多少数字是偶数或奇数，因此在检查源数组后，它应该为目标数组动态分配内存。它还应该返回两个新数组的大小。总共有四个项目需要返回：指向两个新数组的指针和两个新数组的大小。显然，你必须使用按引用传递。编写该函数的标准 C 方式如下：

```cpp
void separateOddsAndEvens(const int arr[], int size, int** odds,
                          int* numOdds, int** evens, int* numEvens)
{
    // First pass to determine array sizes
    *numOdds = 0; *numEvens = 0;
    for (int i = 0; i < size; i++) {
        if (arr[i] % 2 == 1) {
            (*numOdds)++;
        } else {
            (*numEvens)++;
        }
    }
    // Allocate two new arrays of the appropriate size.
    *odds = new int[*numOdds];
    *evens = new int[*numEvens];

    // Copy the odds and evens to the new arrays
    int oddsPos = 0, evensPos = 0;
    for (int i = 0; i < size; i++) {
        if (arr[i] % 2 == 1) {
            (*odds)[oddsPos++] = arr[i];
        } else {
            (*evens)[evensPos++] = arr[i];
        }
    }
}
```

代码片段来自 References\OddsEvensPtrs.cpp

函数的最后四个参数是“引用”参数。为了改变它们所引用的值，separateOddsAndEvens() 必须解引用它们，导致函数体中出现一些难看的语法。

此外，当你想要调用 separateOddsAndEvens() 时，必须传递两个指针的地址，以便函数可以更改实际指针，以及两个 int 的地址，以便函数可以更改实际 int：

![](img/54b594caaf7430c479dc1b5dd490a4e6_306_0.png)

```cpp
int unSplit[10] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int *oddsNums, *evensNums;
int numOdds, numEvens;
separateOddsAndEvens(unSplit, 10, &oddsNums, &numOdds, &evensNums, &numEvens);
```

代码片段来自 References\OddsEvensPtrs.cpp

如果这种语法让你恼火（它应该会），你可以使用引用来编写相同的函数，以获得真正的按引用传递语义：

![](img/54b594caaf7430c479dc1b5dd490a4e6_306_1.png)

```cpp
void separateOddsAndEvens(const int arr[], int size, int*& odds,
                          int& numOdds, int*& evens, int& numEvens)
{
    numOdds = numEvens = 0;
    for (int i = 0; i < size; i++) {
        if (arr[i] % 2 == 1) {
            numOdds++;
        } else {
            numEvens++;
        }
    }
    odds = new int[numOdds];
    evens = new int[numEvens];
    int oddsPos = 0, evensPos = 0;
    for (int i = 0; i < size; i++) {
        if (arr[i] % 2 == 1) {
            odds[oddsPos++] = arr[i];
        } else {
            evens[evensPos++] = arr[i];
        }
    }
}
```

代码片段来自 References\OddsEvensRefs.cpp

在这种情况下，odds 和 evens 参数是 int* 的引用。separateOddsAndEvens() 可以修改用作函数参数的 int*（通过引用），而无需任何显式解引用。相同的逻辑适用于 numOdds 和 numEvens，它们是 int 的引用。

使用此版本的函数，你不再需要传递指针或 int 的地址。引用参数会自动为你处理：

```cpp
int unSplit[10] = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
int *oddNums, *evenNums;
int numOdds, numEvens;
separateOddsAndEvens(unSplit, 10, oddNums, numOdds, evenNums, numEvens);
```

代码片段来自 References\OddsEvensRefs.cpp

建议尽可能避免使用动态分配的数组，以使你的生活更轻松。例如，通过使用 STL vector 容器，之前的 separateOddsAndEvens() 可以重写得更加紧凑和优雅，因为所有内存分配和释放都会自动发生。

```cpp
void separateOddsAndEvens(const vector<int>& arr,
                          vector<int>& odds, vector<int>& evens)
{
    for (auto i : arr)
    {
        if (i % 2 == 1)
            odds.push_back(i);
        else
            evens.push_back(i);
    }
}
```

代码片段来自 References\OddsEvensVector.cpp

此版本可以按以下方式使用：

```cpp
vector<int> vecUnSplit = { 1, 2, 3, 4, 5, 6, 7, 8, 9, 10};
vector<int> odds, evens;
separateOddsAndEvens(vecUnSplit, odds, evens);
```

代码片段来自 References\OddsEvensVector.cpp

STL vector 容器在第 12 章中有更详细的讨论。

## 右值引用

在 C++ 中，左值是可以取地址的东西，例如命名变量。这个名称来自它们通常出现在赋值语句左侧的事实。另一方面，右值是任何不是左值的东西，例如常量值、临时对象或值。通常，右值位于赋值运算符的右侧。

C++11 引入了一个新概念，即右值引用，它是对右值的引用。特别是，当右值是临时对象时适用此概念。右值引用的目的是允许方法（特别是但不限于拷贝构造函数和 operator=），以便在涉及临时副本时可以选择特定方法。其后果是，某些通常涉及复制大值的操作可以通过简单地复制指向这些值的指针来实现，因为知道临时对象将被销毁。

方法可以通过在参数规范中使用 && 来指定右值引用参数，例如 type&& name。通常，临时对象会被视为 const type&，但当存在使用右值引用的方法时，临时对象可以解析为此重载。

然而，右值引用不仅限于函数参数。你可以声明右值引用类型的变量并对其赋值，尽管这种用法不常见。考虑以下代码，在 C++ 中是非法的：

```cpp
int& i = 2; // Invalid: reference to a constant
int a = 2, b = 3;
int& j = a + b; // Invalid: reference to a temporary
```

使用右值引用，以下是完全合法的：

```cpp
int&& i = 2;
int a = 2, b = 3;
int&& j = a + b;
```

如前例所示的独立右值引用很少直接使用。然而，它们作为函数或方法的参数可能很有用，如下例所示。代码首先定义了两个 incr() 函数，一个接受左值引用，另一个接受右值引用。

```cpp
// Increment value using lvalue reference parameter.
void incr(int& value)
{
    cout << "increment with lvalue reference" << endl;
    ++value;
}

// Increment value using rvalue reference parameter.
void incr(int&& value)
{
    cout << "increment with rvalue reference" << endl;
}
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_308_0.png)

