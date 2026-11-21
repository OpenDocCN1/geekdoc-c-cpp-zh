

下面将在屏幕上输出 -$10.00：

```
amount3.output(cout);
```

你可以以类似于在显示 11.6 中重载取负运算符的方式重载 ++ 和 -- 运算符。重载定义适用于运算符在前缀位置使用时，例如 ++x 和 --x。++ 和 -- 的后缀版本，例如 x++ 和 x--，以不同的方式处理，但我们不会讨论这些后缀版本。（嘿，你不可能在第一门课中学到一切！）

## Overloading >> and <<

<< 是一个运算符。我们与 cout 一起使用的插入运算符 << 是一个二元运算符，类似于二元运算符 + 或 -。例如，请考虑以下内容：

```
cout << "Hello out there.\n";
```

运算符是 <<，第一个操作数是输出流 cout，第二个操作数是字符串值 "Hello out there.\n"。你可以更改这两个操作数中的任何一个。如果 fout 是 ofstream 类型的输出流，并且 fout 已通过调用 open 连接到一个文件，那么你可以用 fout 替换 cout，字符串将改为写入连接到 fout 的文件。当然，你也可以将字符串 "Hello out there.\n" 替换为另一个字符串、变量或数字。由于插入运算符 << 是一个运算符，你应该能够像重载 + 和 - 等运算符一样重载它。这是正确的，但在重载输入和输出运算符 >> 和 << 时，还有几个需要注意的细节。

## Overloading <<

在我们之前对类 Money 的定义中，我们使用成员函数 output 来输出 Money 类型的值（显示 11.3 至 11.6）。这已经足够，但如果我们能简单地使用插入运算符 << 来输出 Money 类型的值，如下所示，那将更好：

```
Money amount(100);
cout << "I have " << amount << " in my purse.\n";
```

而不是像这里所示那样使用成员函数 output：

```
Money amount(100);
cout << "I have ";
amount.output(cout);
cout << " in my purse.\n";
```

重载运算符 << 时的一个问题是，在像下面这样的表达式中使用 << 时，应该返回什么值：

```
cout << amount
```

### DISPLAY 11.6 Overloading a Unary Operator

```
1 //Class for amounts of money in U.S. currency.
2 class Money
3 {
4 public:
5     friend Money operator +(const Money& amount1, const Money& amount2);
6
7     friend Money operator -(const Money& amount1, const Money& amount2);
8     //Precondition: amount1 and amount2 have been given values.
9     //Returns amount1 minus amount2.
10
11    friend Money operator -(const Money& amount);
12    //Precondition: amount has been given a value.
13    //Returns the negative of the value of amount.
14
15    friend bool operator ==(const Money& amount1, const Money& amount2);
16
17    Money(long dollars, int cents);
18    Money(long dollars);
19    Money( );
20
21    double get_value( ) const;
22    void input(istream& ins);
23    void output(ostream& outs) const;
24
25 private:
26    long all_cents;
27 };
```

这是显示 11.5 中给出的类 Money 的改进版本。

我们省略了包含指令和一些注释，但你应该在程序中包含它们。

<任何其他函数声明以及程序的主体部分放在此处。>

```
22 Money operator -(const Money& amount1, const Money& amount2)
23 {
24     Money temp;
25     temp.all_cents = amount1.all_cents - amount2.all_cents;
26     return temp;
27 }
```

```
28 Money operator -(const Money& amount)
29 {
30     Money temp;
31     temp.all_cents = -amount.all_cents;
32     return temp;
33 }
```

<其他函数定义与显示 11.5 中的相同。>

这个表达式中的两个操作数是 cout 和 amount，求值该表达式应导致 amount 的值写入屏幕。但是，如果 << 是像 + 或 * 这样的运算符，那么上面的表达式也应该返回某个值。毕竟，像 n1 + n2 这样的其他操作数的表达式会返回值。但是 cout << amount 返回什么？要获得这个问题的答案，我们需要查看涉及 << 的更复杂的表达式。

## Chains of <<

让我们考虑以下表达式，它涉及使用 << 求值一系列表达式。

```
cout << "I have " << amount << " in my purse.\n";
```

如果你将运算符 << 视为与其他运算符（例如 +）类似，那么上面的内容应该（并且实际上是）等价于以下内容：

```
(cout << "I have ") << amount << " in my purse.\n";
```

<< 应该返回什么值才能理解这个表达式？首先求值的子表达式是：

```
(cout << "I have ")
```

如果事情要顺利进行，那么子表达式最好返回 cout，以便计算可以按以下方式继续：

```
(cout << amount) << " in my purse.\n";
```

如果事情要继续顺利进行，(cout << amount) 也最好返回 cout，以便计算可以按以下方式继续：

```
cout << " in my purse.\n";
```

## << returns a stream

这在显示 11.7 中有所说明。运算符 << 应该返回其第一个参数，即 ostream 类型的流。

因此，重载运算符 <<（用于类 Money）的声明应如下所示：

```
class Money
{
public:
    ...
    friend ostream& operator <<(ostream& outs, const Money& amount);
    //Precondition: If outs is a file output stream, then outs
    //has already been connected to a file.
    //Postcondition: A dollar sign and the amount of money
    //recorded in the calling object have been sent to the output
    //stream.
    ...
}
```

一旦我们重载了插入（输出）运算符 <<，我们将不再需要成员函数 output，因此可以从中删除 output

### DISPLAY 11.7 << as an Operator

```
1 cout << "I have " << amount << " in my purse.\n";
2 means the same as
3
4 ((cout << "I have ") << amount) << " in my purse.\n";
5
6 and is evaluated as follows:
7
8 First evaluate (cout << "I have "), which returns cout:
9
10 ((cout << "I have ") << amount) << " in my purse.\n";
11
12 and the string "I have " is output.
13
14 (cout << amount) << " in my purse.\n";
15
16
17 Then evaluate (cout << amount), which returns cout:
18
19 cout << amount << " in my purse.\n";
20
21 and the value of amount is output.
22
23 cout << " in my purse.\n";
24
25 Then evaluate cout << " in my purse.\n", which returns cout:
26
27 cout << " in my purse.\n";
28
29 and the string " in my purse.\n" is output.
30
31 cout;
32 Since there are no more << operators, the process ends.
```

我们对类 Money 的定义。重载运算符 << 的定义与成员函数 output 非常相似。大致形式，重载运算符的定义如下所示：

```
ostream& operator<<(ostream& outs, const Money& amount)
{
/*This part is the same as the body of Money::output
that is given in Display 11.3 (except that all_cents
is replaced with amount.all_cents.)*/
return outs;
}
```

## << and >> return a reference

在重载运算符 << 的前面函数声明和定义中，还有一件事需要解释。返回类型 ostream& 中的 & 是什么意思？最简单的答案是，每当运算符（或函数）返回一个流时，你必须在返回类型的名称末尾添加 &。这个简单的规则将允许你重载运算符 << 和 >>。然而，尽管这是一个很好的实用规则，可以让你编写类定义和程序，但它并不十分令人满意。你不需要知道 & 到底意味着什么，但如果我们解释它，那将消除告诉你添加 & 的规则中的一些神秘感。

### Returning a reference

当你在返回类型的名称中添加 & 时，你表示运算符（或函数）返回一个引用。我们迄今看到的所有函数和运算符都返回值。但是，如果返回类型是流，你不能简单地返回流的值。在流的情况下，流的值是整个文件、键盘或屏幕，返回这些东西可能没有意义。因此，你想返回流本身，而不是流的值。当你在返回类型的名称中添加 & 时，你表示运算符（或函数）返回一个引用，这意味着你返回对象本身，而不是对象的值。

提取运算符 >> 的重载方式与我们为插入运算符 << 描述的方式类似。但是，对于提取（输入）运算符 >>，第二个参数将是接收输入值的对象，因此第二个参数必须是普通的按引用传递参数。大致形式，重载提取运算符 >> 的定义如下所示：

```
istream& operator >> (istream& ins, Money& amount)
{
    <This part is the same as the body of
    Money::input given in Display 11.3 (except that
    all_cents is replaced with amount.all_cents.)>
    return ins;
}
```

重载运算符 << 和 >> 的完整定义在显示 11.8 中给出，我们再次重写了类 Money。这次我们重写该类，以便重载运算符 << 和 >>，从而允许我们将这些运算符与 Money 类型的值一起使用。

## Overloading >> and <<

输入和输出运算符 >> 和 << 可以像其他任何运算符一样重载。返回的值必须是流。返回值的类型必须在类型名称末尾添加 & 符号。函数声明和函数定义的开头如下一页所示。有关示例，请参见显示 11.8。

(未完待续)

