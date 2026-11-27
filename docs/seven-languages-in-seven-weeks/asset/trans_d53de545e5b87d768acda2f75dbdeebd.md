

对象。你可能拿起这本书是为了探索函数式编程语言。其中一些语言，例如 Scala，通过加入面向对象概念来混合编程模型。还有几十种其他编程模型。基于栈的语言，例如 PostScript 或 Forth，使用一个或多个栈作为语言的核心特性。基于逻辑的语言，例如 Prolog，围绕规则构建。原型语言，例如 Io、Lua 和 Self，使用对象而不是类作为对象定义甚至继承的基础。

Ruby 是纯粹的面向对象语言。在本章中，你将看到 Ruby 将这一概念推向了何种程度。让我们来看看一些基本对象：

```
=> 4
=> 4
=> 4.class
=> Fixnum
=> 4 + 4
=> 8
=> 4.methods
=> ["inspect", "%", "<<", "singleton_method_added", "numerator", ...
"*", "+", "to_i", "methods", ...
]
```

我从这个列表中省略了一些方法，但你大概明白了。Ruby 中几乎万物皆对象，一直到每个单独的数字。数字是一个具有名为 Fixnum 的类的对象，而名为 methods 的方法返回一个方法数组（Ruby 用方括号表示数组）。事实上，你可以使用点运算符在对象上调用任何方法。

## 决策

程序的存在就是为了做决策，因此不难理解，语言做决策的方式是一个核心概念，它塑造了你在特定语言中编码和思考的方式。Ruby 在许多方面与大多数面向对象和过程式语言类似。请看这些表达式：

```
=> x < 4
=> 4
=> x < 5
=> true
=> x <= 4
=> true
=> x > 4
=> false
=> false.class
=> FalseClass
=> true.class
=> TrueClass
```

因此，Ruby 有求值为 true 或 false 的表达式。名副其实，true 和 false 也是一等对象。你可以使用它们来有条件地执行代码：

```
>> x = 4
=> 4
>> puts 'This appears to be false.' unless x == 4
=> nil
>> puts 'This appears to be true.' if x == 4
This appears to be true.
=> nil
>> if x == 4
>>   puts 'This appears to be true.'
>> end
This appears to be true.
=> nil
>> unless x == 4
>>   puts 'This appears to be false.'
>> else
>>   puts 'This appears to be true.'
>> end
This appears to be true.
=> nil
>> puts 'This appears to be true.' if not true
=> nil
>> puts 'This appears to be true.' if !true
=> nil
```

我非常喜欢 Ruby 对简单条件语句的设计选择。在使用 if 或 unless 时，你可以同时使用块形式（if condition, statements, end）或单行形式（statement if condition）。对某些人来说，if 的单行版本令人反感。但在我看来，它允许你在一行代码中表达一个单一的想法：

```
order.calculate_tax unless order.nil?
```

当然，你可以在块中表达前面的内容，但这会给本应是单一连贯思想的内容增加额外的噪音。当你能将一个简单的想法浓缩为一行代码时，你就让阅读你的代码变得不那么沉重。我也喜欢 unless 的概念。你可以用 not 或 ! 来表达相同的想法，但 unless 表达得更好。

while 和 until 类似：

```
>> x = x + 1 while x < 10
=> nil
>> x
=> 10
>> x = x - 1 until x == 1
```

```
=> nil
=> x
=> 1
=> while x < 10
=>   x = x + 1
=>   puts x
=> end
2
3
4
5
6
7
8
9
10
=> nil
```

请注意，= 用于赋值，== 用于测试相等性。在 Ruby 中，每个对象都有其相等性的概念。如果数值相等，则数字相等。

你也可以使用 true 和 false 以外的值作为表达式：

```
=> puts 'This appears to be true.' if 1
This appears to be true.
=> nil
=> puts 'This appears to be true.' if 'random string'
(irb):31: warning: string literal in condition
This appears to be true.
=> nil
=> puts 'This appears to be true.' if 0
This appears to be true.
=> nil
=> puts 'This appears to be true.' if true
This appears to be true.
=> nil
=> puts 'This appears to be true.' if false
=> nil
=> puts 'This appears to be true.' if nil
=> nil
```

因此，除了 nil 和 false 之外的一切都求值为 true。C 和 C++ 程序员，请注意。0 是 true！

逻辑运算符的工作方式与 C、C++、C# 和 Java 中类似，只有少数例外。and（或者 &&）是逻辑与。or（或者 ||）是逻辑或。使用这些测试时，解释器只会执行代码直到测试值明确为止。使用 & 或 | 在执行整个表达式的同时进行比较。以下是这些概念的实际应用：

```
>> true and false
=> false
>> true or false
=> true
>> true && false
=> false
```

```
>> true && this_will_cause_an_error
NameError: undefined local variable or method `this_will_cause_an_error'
    for main:Object
    from (irb):59
```

```
>> false && this_will_not_cause_an_error
=> false
>> true or this_will_not_cause_an_error
=> true
>> true || this_will_not_cause_an_error
=> true
>> true | this_will_not_cause_an_error
```

```
>> true | this_will_cause_an_error
NameError: undefined local variable or method `this_will_cause_an_error'
    for main:Object
    from (irb):2
    from :0
```

```
>> true | false
=> true
```

这里没有魔法。你通常会使用这些命令的短路版本。

## 鸭子类型

让我们深入了解 Ruby 的类型模型。你首先需要知道的是，当你在类型上出错时，Ruby 会给你多少保护。我们说的是类型安全。强类型语言会对某些操作检查类型，并在你造成任何损害之前检查类型。这种检查可以在你将代码提交给解释器或编译器时发生，也可以在你执行代码时发生。请看这段代码：

```
>> 4 + 'four'
TypeError: String can't be coerced into Fixnum
    from (irb):51:in `+'
    from (irb):51
```

```
>> 4.class
=> Fixnum
>> (4.0).class
=> Float
>> 4 + 4.0
=> 8.0
```

因此，Ruby 是强类型的，² 这意味着当类型冲突时你会得到一个错误。Ruby 在运行时而不是编译时进行这些类型检查。为了证明这一点，我将比平时更早地向你展示如何定义函数。关键字 def 定义函数但不执行它。输入这段代码：

```
>> def add_them_up
>>   4 + 'four'
>> end
=> nil
>> add_them_up
TypeError: String can't be coerced into Fixnum
  from (irb):56:in `+'
  from (irb):56:in `add_them_up'
  from (irb):58
```

因此，Ruby 在你实际尝试执行代码之前不进行类型检查。这个概念称为 _动态类型_。它有缺点：你无法像静态类型那样捕获那么多错误，因为编译器和工具可以在静态类型系统中捕获更多错误。但 Ruby 的类型系统也有几个潜在优势。你的类不必继承自同一个父类才能以相同的方式使用：

```
>> i = 0
=> 0
>> a = [ '100', 100.0 ]
=> ["100", 100.0]
>> while i < 2
>>   puts a[i].to_i
>>   i = i + 1
>> end
100
100
```

你刚刚看到了鸭子类型的实际应用。数组的第一个元素是 String，第二个是 Float。相同的代码通过 to_i 将每个转换为整数。鸭子类型不关心底层类型可能是什么。如果它走起路来像鸭子，叫起来像鸭子，那就是鸭子。在这种情况下，quack 方法就是 to_i。

3. 我对你撒了点小谎，但只撒了一点点。从这里往后的两个例子中，你会看到我在运行时修改现有类。理论上，用户可以修改一个类使其面目全非并击败类型安全，因此在最严格的意义上，Ruby 不是强类型的。但大部分时间，Ruby 的行为就像一种强类型语言。

鸭子类型对于整洁的面向对象设计至关重要。设计哲学的一个重要原则是面向接口编程而非面向实现。如果你使用鸭子类型，这种哲学很容易支持，只需很少的额外形式。如果一个对象有 push 和 pop 方法，你可以把它当作堆栈来处理。如果没有，就不能。

## 第一天我们学到了什么

到目前为止，你只是浅尝辄止地了解了基础知识。它是一种解释型面向对象语言。几乎万物皆对象，并且很容易访问任何对象的部分，例如方法和类。Ruby 是鸭子类型的，并且 Ruby 大部分时间表现得像一种强类型语言，尽管一些学者可能会对此提出异议。它是一种自由奔放的语言，允许你做几乎任何事情，包括修改 NilClass 和 String 等核心类。现在让我放手让你进行一些自学。

## 第一天自学

那么，你已经和 Ruby 有了第一次约会。现在是时候写一点代码了。在这个会话中，你不会编写完整的程序。相反，你将使用 irb 来执行几段 Ruby 代码片段。在继续之前，请尽力解决每个问题。

### 查找：

- Ruby API
- 《Programming Ruby: The Pragmatic Programmer's Guide》的免费在线版本 [TFH08]
- 替换字符串部分内容的方法
- 关于 Ruby 正则表达式的信息
- 关于 Ruby 范围的信息

### 执行：

- 打印字符串 "Hello, world."
- 对于字符串 "Hello, Ruby,"，查找单词 "Ruby" 的索引。
- 打印你的名字十次。
- 打印字符串 "This is sentence number 1,"，其中数字 1 从 1 变化到 10。
- 从文件运行 Ruby 程序。

