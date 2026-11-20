

```cpp
cout << "Enter the first two Fibonacci "
     << "numbers: ";
cin >> firstFibonacciNum >> secondFibonacciNum;
cout << endl;

cout << "The first two Fibonacci numbers are "
     << firstFibonacciNum << " and "
     << secondFibonacciNum
     << endl;

cout << "Enter the position of the desired "
     << "Fibonacci number: ";
cin >> nthFibonacci;
cout << endl;

cout << "The Fibonacci number at position "
     << nthFibonacci << " is "
     << nthFibonacciNum(firstFibonacciNum, secondFibonacciNum,
                         nthFibonacci)
     << endl;

return 0;
}
```

![](img/aa84ba351d82a9d82a66bc1df372151c_417_0.png)

```cpp
int nthFibonacciNum(int first, int second, int nthFibNum)
{
    int current;
    int counter;

    if (nthFibNum == 1)
        current = first;
    else if (nthFibNum == 2)
        current = second;
    else
    {
        counter = 3;

        while (counter <= nthFibNum)
        {
            current = second + first;
            first = second;
            second = current;
            counter++;
        } //end while
    } //end else

    return current;
}
```

## 示例运行

在这些示例运行中，用户输入部分已加亮显示。

### 示例运行 1

输入前两个斐波那契数：12 16

前两个斐波那契数是 12 和 16

输入所需斐波那契数的位置：10

位置 10 处的斐波那契数是 796

### 示例运行 2

输入前两个斐波那契数：1 1

前两个斐波那契数是 1 和 1

输入所需斐波那契数的位置：15

位置 15 处的斐波那契数是 610

以下是一个返回布尔值的函数示例。

## 示例 6-6（回文）

在此示例中，设计了一个名为 isPalindrome 的函数，如果字符串是回文则返回 true，否则返回 false。如果字符串正向和反向读取相同，则它是回文字符串。例如，字符串 "madamimadam"、"5*"、"434" 和 "789656987" 均为回文字符串。

假设 str 是一个字符串。要判断 str 是否为回文，首先比较 str 的第一个字符和最后一个字符。如果它们不相同，则 str 不是回文，因此函数应返回 false。如果 str 的第一个字符和最后一个字符相同，则将第二个字符与倒数第二个字符进行比较，以此类推。

请注意，如果 length = str.length()，即 str 中的字符数，则需要将 str[0] 与 str[length - 1]、str[1] 与 str[length - 2] 进行比较，通常情况下将 str[i] 与 str[length - 1 - i] 进行比较，其中 0 <= i <= length / 2。

以下算法实现了上述讨论：

- 1. int length = str.length();
- 2. for (int i = 0; i < length / 2; i++)
    if (str[i] != str[length - 1 - i])
        return false;
    return true;

以下函数实现了该算法：

```cpp
bool isPalindrome(string str)
{
int length = str.length(); //Step 1
for (int i = 0; i < length / 2; i++)
    if (str[i] != str[length - 1 - i])
        return false;
return true;
}
```

## 示例 6-7（有线电视公司）

第 4 章包含一个计算有线电视公司账单的程序。在该程序中，所有编程指令都封装在函数 main 中。在此，我们使用用户定义的函数重写同一程序，进一步阐述结构化编程。

由于有两种客户类型，即住宅客户和商业客户，因此程序包含两个独立的函数：一个用于计算住宅客户的账单，另一个用于计算商业客户的账单。这两个函数都计算账单金额，然后将账单金额返回给函数 main。函数 main 打印应付金额。我们将计算住宅账单的函数称为 residential，将计算商业账单的函数称为 business。计算账单的公式与之前相同。

函数 residential：要计算住宅账单，需要知道客户订阅的高级频道数量。根据高级频道数量，可以计算账单金额。计算账单金额后，该函数使用 return 语句返回账单金额。以下四个步骤描述了该函数：

- a. 提示用户输入高级频道数量。
- b. 读取高级频道数量。
- c. 计算应付金额。
- d. 返回应付金额。

该函数包含一条提示用户输入高级频道数量的语句（步骤 a）和一条读取高级频道数量的语句（步骤 b）。计算账单金额所需的其他项目，例如基本服务连接费和账单处理费，均定义为命名常量（在函数 main 定义之前）。因此，计算账单金额时，该函数不需要从函数 main 获取任何值。因此，该函数没有参数。

根据前面的讨论，函数 residential 需要局部变量来存储高级频道数量和账单金额。该函数仅需要这两个局部变量来计算账单金额：

```cpp
int noOfChannels; //number of premium channels
double bAmount; //billing amount
```

现在可以按如下方式编写函数 residential 的定义：

```cpp
double residential()
{
    int noOfChannels; //number of premium channels
    double bAmount; //billing amount

    cout << "Enter the number of premium "
         << "channels used: ";
    cin >> noOfChannels;
    cout << endl;

    bAmount = RES_BILL_PROC_FEES +
         RES_BASIC_SERV_COST +
         noOfChannels * RES_COST_PREM_CHANNEL;

    return bAmount;
}
```

函数 business：要计算商业账单，需要知道客户订阅的基本服务连接数量和高级频道数量。然后，根据这些数字，可以计算账单金额。随后使用 return 语句返回账单金额。以下六个步骤描述了该函数：

- a. 提示用户输入基本服务连接数量。
- b. 读取基本服务连接数量。
- c. 提示用户输入高级频道数量。
- d. 读取高级频道数量。
- e. 计算应付金额。
- f. 返回应付金额。

该函数包含提示用户输入基本服务连接数量和高级频道数量的语句（步骤 a 和 c）。该函数还包含输入基本服务连接数量和高级频道数量的语句（步骤 b 和 d）。计算账单金额所需的其他项目，例如基本连接费和账单处理费，均定义为命名常量（在函数 main 定义之前）。因此，计算金额时，该函数不需要从函数 main 获取任何值。因此，它没有参数。

根据前面的讨论，函数 business 需要变量来存储基本服务连接数量、高级频道数量以及账单金额。事实上，该函数仅需要这三个局部变量来计算账单金额：

```cpp
int noOfBasicServiceConnections;
int noOfChannels; //number of premium channels
double bAmount; //billing amount
```

现在可以按如下方式编写函数 business 的定义：

```cpp
double business()
{
    int noOfBasicServiceConnections;
    int noOfPremiumChannels; //number of premium channels
    double bAmount; //billing amount

    cout << "Enter the number of basic "
         << "service connections: ";
    cin >> noOfBasicServiceConnections;
    cout << endl;
    cout << "Enter the number of premium "
         << "channels used: ";
    cin >> noOfPremiumChannels;
    cout << endl;

    if (noOfBasicServiceConnections <= 10)
        bAmount = BUS_BILL_PROC_FEES + BUS_BASIC_SERV_COST +
                  noOfPremiumChannels * BUS_COST_PREM_CHANNEL;
    else
        bAmount = BUS_BILL_PROC_FEES + BUS_BASIC_SERV_COST +
                  (noOfBasicServiceConnections - 10) *
                  BUS_BASIC_CONN_COST +
                  noOfPremiumChannels * BUS_COST_PREM_CHANNEL;

    return bAmount;
}
```

主程序的算法如下：

- 1. 要以固定小数格式（带小数点和尾随零）输出浮点数，请设置操纵符 `fixed` 和 `showpoint`。
- 2. 要将浮点数输出到两位小数，请将精度设置为两位小数。
- 3. 提示用户输入账户号码。
- 4. 获取账户号码。
- 5. 提示用户输入客户类型。
- 6. 获取客户类型。
- 7. a. 如果客户类型是 `R` 或 `r`，
    - i. 调用函数 `residential` 来计算账单。
    - ii. 打印账单。
   b. 如果客户类型是 `B` 或 `b`，
    - i. 调用函数 `business` 来计算账单。
    - ii. 打印账单。
   c. 如果客户类型不是 `R`、`r`、`B` 或 `b`，则是无效的客户类型。

