

## DISPLAY 11.3 Money 类—第 1 版（第 2 部分，共 4 部分）

```cpp
int digit_to_int(char c);
//Function declaration for function used in the definition of Money::input:
//Precondition: c is one of the digits '0' through '9'.
//Returns the integer for the digit; for example, digit_to_int('3') returns 3.

int main( )
{
    Money your_amount, my_amount(10, 9), our_amount;
    cout << "Enter an amount of money: ";
    your_amount.input(cin);
    cout << "Your amount is ";
    your_amount.output(cout);
    cout << endl;
    cout << "My amount is ";
    my_amount.output(cout);
    cout << endl;

    if (equal(your_amount, my_amount))
        cout << "We have the same amounts.\n";
    else
        cout << "One of us is richer.\n";
    our_amount = add(your_amount, my_amount);
    your_amount.output(cout);
    cout << " + ";
    my_amount.output(cout);
    cout << " equals ";
    our_amount.output(cout);
    cout << endl;
    return 0;
}

Money add(Money amount1, Money amount2)
{
    Money temp;
    temp.all_cents = amount1.all_cents + amount2.all_cents;
    return temp;
}

bool equal(Money amount1, Money amount2)
{
    return (amount1.all_cents == amount2.all_cents);
}

Money::Money(long dollars, int cents)
{ if (dollars * cents < 0) //If one is negative and one is positive
    {
         cout << "Illegal values for dollars and cents.\n";
         exit(1);
    }
    all_cents = dollars * 100 + cents;
 }
```

## DISPLAY 11.3 Money 类—第 1 版（第 3 部分，共 4 部分）

```cpp
Money::Money(long dollars) : all_cents(dollars * 100)
{
    //Body intentionally blank.
}

Money::Money() : all_cents(0)
{
    //Body intentionally blank.
}

double Money::get_value( )
{
    return (all_cents * 0.01);
}

//Uses iostream, cctype, cstdlib:
void Money::input(istream& ins)
{
    char one_char, decimal_point, digit1, digit2;
    //digits for the amount of cents
    long dollars;
    int cents;
    bool negative;//set to true if input is negative.

    ins >> one_char;
    if (one_char == '-')
    {
        negative = true;
        ins >> one_char; //read '$'
    }
    else
        negative = false;

    //if input is legal, then one_char == '$'
    ins >> dollars >> decimal_point >> digit1 >> digit2;

    if (one_char == '$' || decimal_point == '.'
        || !isdigit(digit1) || !isdigit(digit2))
```

## DISPLAY 11.3 Money 类—第 1 版（第 4 部分，共 4 部分）

```cpp
130 {
131 cout << "Error illegal form for money input\n";
132 exit(1);
133 }
134 cents = digit_to_int(digit1) * 10 + digit_to_int(digit2);
135
136 all_cents = dollars * 100 + cents;
137 if (negative)
138 all_cents = -all_cents;
139 }
140
141 //Uses cstdlib and iostream:
142 void Money::output(ostream& outs)
143 {
144 long positive_cents, dollars, cents;
145 positive_cents = labs(all_cents);
146 dollars = positive_cents / 100;
147 cents = positive_cents % 100;
148
149 if (all_cents < 0)
150 outs << "-$" << dollars << '.';
151 else
152 outs << "$" << dollars << '.';
153
154 if (cents < 10)
155 outs << '0';
156 outs << cents;
157 }
158
159 int digit_to_int(char c)
160 {
161 return (static_cast<int>(c) - static_cast<int>('0'));
162 }
```

### 示例对话

```cpp
Enter an amount of money: $123.45
Your amount is $123.45
My amount is $10.09
One of us is richer.
$123.45 + $10.09 equals $133.54
```

下面的赋值语句将构成输入金额分（cents）部分的两个数字转换为一个整数，并将其存储在局部变量 cents 中：

```cpp
cents = digit_to_int(digit1) * 10 + digit_to_int(digit2);
```

执行此赋值语句后，cents 的值即为输入金额中的分数。

辅助函数 digit_to_int 接受一个数字参数，例如 '3'，并将其转换为相应的 int 值，例如 3。我们需要这个辅助函数，因为成员函数 input 将表示分数的两个数字读取为两个 char 类型的值，并存储在局部变量 digit1 和 digit2 中。但是，一旦这些数字被读入计算机，我们就希望将其作为数字使用。因此，我们使用函数 digit_to_int 将诸如 '3' 这样的数字转换为诸如 3 这样的数字。函数 digit_to_int 的定义在显示 11.3 中给出。你可以放心地简化它，相信该定义能完成其预定功能，并将该函数视为黑箱。你只需要知道 digit_to_int('0') 返回 0，digit_to_int('1') 返回 1，依此类推。不过，要了解该函数的工作原理并不太困难，因此你可能希望阅读紧随其后的可选部分。它解释了 digit_to_int 的实现。

一旦局部变量 dollars 和 cents 分别被设置为输入金额中的美元数和分数，设置成员变量 all_cents 就很容易了。下面的赋值语句将 all_cents 设置为正确的分数：

```cpp
all_cents = dollars * 100 + cents;
```

但是，这总是将 all_cents 设置为正数。如果金额为负数，则必须将 all_cents 的值从正数改为负数。这是通过下面的语句完成的：

```cpp
if (negative)
    all_cents = -all_cents;
```

成员函数 output（显示 11.3）根据成员变量 all_cents 的值计算美元数和分数。它使用整数除以 100 来计算美元数。例如，如果 all_cents 的值为 995（分），则美元数为 995/100，即 9，分数为 995%100，即 95。因此，当 all_cents 的值为 995（分）时，输出的值将是 $9.95。

成员函数 output 的定义需要对输出负金额做特殊处理。负数的整数除法没有标准定义，且可能因实现而异。为避免此问题，我们在执行除法之前先取 all_cents 中数值的绝对值。为计算绝对值，我们使用预定义函数 labs。函数 labs 返回其参数的绝对值，与函数 abs 类似，labs 接受 long 类型的参数并返回 long 类型的值。函数 labs 位于头文件 cstdlib 的库中，与函数 abs 相同。（某些 C++ 版本不包含 labs。如果你的 C++ 实现不包含 labs，你可以轻松自行定义该函数。）

### digit_to_int 的实现（可选）

此处重现了来自显示 11.3 的函数 digit_to_int 的定义：

```cpp
int digit_to_int(char c)
{
    return (static_cast<int>(c) - static_cast<int>('0'));
}
```

乍一看，返回值的公式可能有点奇怪，但细节并不复杂。要转换的数字——例如 '3'——是参数 c，返回值将是相应的 int 值——在此例中为 3。如我们在第 2 章和第 6 章中指出的，char 类型的值被实现为数字。不幸的是，实现数字 '3' 的数字并不是数字 3。类型 static_cast<int>(c) 生成实现字符 c 的数字，并将该数字转换为 int 类型。这将 c 从 char 类型更改为 int 类型的数字，但不幸的是，并不是我们想要的数字。例如，static_cast<int>('3') 不是 3，而是某个其他数字。我们需要将 static_cast<int>('3') 转换为与 c 对应的数字（例如，'3' 到 3）。那么，让我们看看必须如何调整 static_cast<int>(c) 才能得到我们想要的数字。

我们知道数字是按顺序排列的。因此 static_cast<int>('0') + 1 等于 static_cast<int>('1')；static_cast<int>('1') + 1 等于 static_cast<int>('2')；static_cast<int>('2') + 1 等于 static_cast<int>('3')，依此类推。知道数字按此顺序排列，就足以看出 digit_to_int 返回正确的值。如果 c 是 '0'，则返回的值是

```cpp
static_cast<int>(c) - static_cast<int>('0')
```

即

```cpp
static_cast<int>('0') - static_cast<int>('0')
```

所以 digit_to_int('0') 返回 0。

现在让我们考虑当 c 的值为 '1' 时会发生什么。此时返回的值是 static_cast<int>(c) - static_cast<int>('0')，即 static_cast<int>('1') - static_cast<int>('0')。这等于 (static_

