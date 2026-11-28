# Python 编程十诫：初学者实用参考学习手册





```text
While(!Success){
tryagain();
if(tired)
break;
}
```


## 为什么要使用 Python 参考学习手册？

互联网上充斥着复杂且难以理解的编程语言资源。其中不乏优秀资源，但大多数篇幅相当冗长，可能对新程序员并无帮助。因此，我们创建了简单的参考学习手册，涵盖最重要的 Python 主题。我们将其称为 Python 编程的“十诫”。无论你是 Python 新手还是需要复习，这份资源都将帮助你尽快上手。

即使是最有经验、最熟练的编码者，也难以记住编程语言的所有语法、语义和命令。尤其是当你刚接触编程，并且在编写代码时有很多选项可供选择时。

那么，当你需要在代码中快速查找某些内容，或更好地理解某个命令时，你会怎么做？

那就使用我们的 Python 参考学习手册吧！这份 Python 参考学习资料是你学习新编程概念的一站式资源。无论你是刚开始学习 Python，还是正在寻找可用于下一个项目的示例，这本参考学习手册都包含了你所需的一切。它包含许多在开始使用 Python 编码之前你应该熟悉的功能、方法和示例。

## 如何有效使用本 Python 参考手册？

Python 是一种强大而多用途的编程语言，最适合数据科学和科学计算，但也可用于广泛的任务。在深入这些任务之前，请先学习基础知识。本 Python 速查表将协助你做到这一点。它是一本包含语法、示例和其他 Python 相关信息的参考书。当你熟练掌握后，就能将其应用于自己的项目，并将 Python 编程技能提升到专家水平。学习 Python 的最佳方式是实践。这包括编写代码并对其进行测试。你可以从将本参考手册作为首选指南开始。

## 本书不是什么

与其他 Python 参考指南不同，本书不解释如何在计算机上设置或安装 Python，也不解释如何配置它。相反，它列出了要成为熟练 Python 编码者所需学习和提升的 10 个最重要主题。本书面向任何对 Python 有初学者水平理解但希望提升技能和知识的人。它是一本带有简单说明和示例的参考书，适合需要弥合编程理论与实践之间鸿沟的人。希望你觉得它有用。

## Python 中的数值数据类型、序列数据类型、布尔值、字典数据类型和集合数据类型是什么？

数据项的分类或归类称为数据类型。它表示值的类型，指定可以对给定数据集执行哪些操作。因为 Python 程序中的一切都是对象，所以数据类型是类，变量是这些类的实例（对象）。图 1.0 展示了五种数据类型以及由它们产生的变量。

![](img/bdd1ba3c6a67f9d828f318e582ba649c_4_0.png)

### 数值数据类型

数值数据类型是 Python 中的基本数据类型。它们存储没有固有顺序的数字。你可以存储不同类型，例如整数、浮点数、复数等。你可以以原生格式和科学计数法存储数字。Python 中有几个用于处理数字的内置函数。其中一些是 int()、float()、complex()、round()、hex()、bin()、oct()。在接下来的几页中，我们将更详细地讨论其中最重要的三个。

### 序列数据类型

Python 有多种序列数据类型，用于存储数据集合。最常见的序列数据类型是字符串、元组和列表。

**字符串**是不可变的字符序列。字符串是 Python 中最常见的数据类型之一。可以使用单引号或双引号创建字符串。例如，“这是一个字符串”或‘这也是一个字符串。’

**元组**也是不可变序列，但它们可以包含任何类型的数据，而不仅仅是字符。元组是一个不能更改的值序列。元组用于创建元组。例如，(‘a’, ‘b’, ‘c’) 或 (1, 2, 3)。

**列表**是可变的数据序列，这意味着你可以从列表中添加或删除元素。列表使用方括号创建。例如，[‘a’, ‘b’, ‘c’] 或 [1, 2, 3]。

每种序列类型都有其自身的优点和缺点。例如，字符串在存储文本数据方面非常高效，但一旦创建便无法更改。元组在存储文本数据方面不如字符串高效，但可用于存储异构数据（不同类型的数据）。列表是最灵活的序列类型，但在内存使用率和性能方面也是效率最低的。




## Python 中的数值数据类型、序列数据类型、布尔类型、字典数据类型和集合数据类型是什么？

### 布尔数据类型

在 Python 中，布尔数据类型只有两个值：True 或 False。Python 中的任何值都可以使用内置函数 "bool()" 转换为布尔值。bool() 函数接受任何 Python 对象，如果被认为为真则返回 "True"，如果被认为为假则返回 "False"。返回布尔数据类型的几个 Python 内置函数如下：not()、and()、or()、in()、not in()、is()、is not()。要创建表达式，布尔数据类型可以与其他数据类型组合使用。例如，它们可以用于 "if 语句" 中来确定某事是真还是假。本参考手册将更深入地探讨这些数据类型。

### 字典数据类型

Python 字典与 Python 列表相似，因为它们都是存储带有唯一键的值的数据结构。与 Python 列表不同，Python 列表每个索引只能捕获一个值，而字典可以使用单个索引捕获多个值。这是通过 dict() 函数完成的。传递给此函数的第一个参数是 (键, 值) 元组的列表。例如：

```
{"name": "John", "age": 23}
```

元组的左侧定义每个值的键。右侧确定值本身。在此示例中，"name" 将是键，"John" 将是相应的值。Python 提供了以下返回字典的内置函数：dict()、set()、frozenset()、sorted()、map()、filter()、reduce()。要创建字典，请使用 dict() 函数。

### 集合数据类型

集合是不同值的无序集合。它们被视为一种数据结构，因为它们可以以快速、紧凑且高效的方式存储和组织数据。它们帮助你跟踪数据并为特定值分配类型。你可以使用它们来存储关于对象或用户的不同类型的信息，而不会与其他变量发生冲突。它们使程序员更容易阅读和理解代码，防止错误，并在过程中更早地捕获逻辑错误。

集合用于组织唯一项目，以便你可以相互比较它们。例如，假设你有一个从 1 到 10 的数字数组，但你需要知道该列表中是否有重复项。你可以使用集合来查找是否有重复项，方法是使用它们的 "union" 函数（将两个集合中的所有元素合并为一个）或它们的 "intersection" 函数（仅返回两个集合共有的元素）。

## Python 数据类型参考表

Python 有几种数据类型。数据类型是数据项的分类或类别。它表示值的类型，指定可以对特定数据执行哪些操作。因为 Python 编程中的一切都是对象，数据类型是类，变量是这些类的实例（对象）。下表列出了五种数据类型、它们的语法和应用。

| 数据类型 | 变量 | 语法 | 基本含义 | Python 中的操作示例 |
| :--- | :--- | :--- | :--- | :--- |
| 1. 布尔类型 | Bool | True 或 False | Python 布尔类型是真或假表达式之一。条件语句常用于 if 语句中，以确定条件的类型是真还是假。 | 有关布尔数据类型的更实际用法，请参阅比较运算符。 |
| 2. 映射 | 字典 | {key: value for key, value in datapoints} | 字典数据类型存储键值对，而其他数据类型仅表示单个值。在字典中，键映射到其关联的值，使得按键检索值变得容易。 | >>> dollar_price = {'Juice': 1.52,<br>'butter': 2.02, 'chips': 1.15}<br># 转换<br>>> dollar_to_yen = 144<br>>> dollar_to_yen = {item: value * dollar_to_yen for item, value<br>in dollar_price.items()}<br>>> print(dollar_price)<br>输出：<br>{'Juice': '218.88', 'butter':<br>'290.88', 'chips': '165.6'} |
| 3. 集合 | 集合 | set() | 不含重复项的无序数据类型集合。作为 Python 集合，集合是可迭代的。元素可以被区分、更改且无序。 | >>> var = set("LovePython")<br>>> print(var)<br>输出：<br>L, v, e, P, y, t, h, n, o |
| 4. 数值数据 | 整数 | int(value [optional]) | 整数是一种数值数据类型，存储可以是正数、负数或零的整数值。 | # 带浮点值的 int() >>> print("int(78.56) is ", int(78.56)) #输出：int(78.56) : 78 # 整数 |
| 4. 数值数据 | 浮点数 | float([x]) | 浮点数是实数的小数表示。 | # 针对整数 >>> print(float(15)) #输出：>>> 15.0 # 注意返回的是小数值 |
| 4. 数值数据 | 复数 | complex([real [,imag]]) | 复数的公式为 (实部 x + 虚部 j)。虚部是可选的。 | >>> z = complex(6, -4) >>> print(z) # 实部和虚部 >>> 输出：(6-4j) |
| 5. 序列类型 | 字符串 | " 或 ' | Python 字符串是由字符组成的不可变数据类型，字符被单引号、双引号或三引号包围。 | >>> single_quote_string = 'Hello' >>> print(single_quote_string) >>> double_quote_string = "Hello" >>> print(double_quote_string) >>> triple_quote_string = """Hello...""" >>> print(triple_quote_string) #输出：Hello Hello Hello |
| 5. 序列类型 | 列表 | mylist[] | 列表类似于数组，它们以有序的方式收集数据。列表高度适应性，因为项目不必是相同类型。 | >>> Var = [9, 'John'] >>> print (Var) #输出：>>> 9, 'John' |
| 5. 序列类型 | 元组 | mytuple() | 元组类似于列表，但元组是不可变的，这意味着它们创建后不能更改。 | >>> Tuple1 = (0, 1, 2) >>> Tuple2 = ('Great') >>> Tuples = (Tuple1, Tuple2) >>> print(Tuple2) #输出：>>> ((0, 1, 2), ('Great')) |

## Python 中正确的变量格式化选项是什么？

编程时，你经常需要保存数据以供以后使用。变量非常适合存储与当前程序相关的少量信息。考虑一个带有 x、y 和 z 等变量的数学问题。在任何给定时间，这些变量都代表特定值。你可以使用这些变量来存储值，以便程序的其余部分知道它们是什么以及在需要再次使用时在哪里找到它们。在 Python 中，有几种方法可以格式化变量，使它们在代码中易于阅读和理解，而不是在黑白文本的海洋中只是另一组字符。乍一看，使用变量格式化选项的规则可能看起来很严格，但这样做是有原因的！

![](img/bdd1ba3c6a67f9d828f318e582ba649c_8_0.png)

### 命名约定

Python 有一套关于变量命名的指南，称为 Python 变量命名约定。这些约定旨在提高代码的可读性，并使其在不同开发人员之间保持一致。

最基本的规则是变量名只能包含字母、数字和下划线。这有助于保持代码整洁且易于阅读。此外，所有变量名都应该是小写。这是因为 Python 区分大小写，因此小写名称不太可能导致错误。另一条重要规则是变量应该具有描述性名称。这意味着它们应该简短但信息丰富，并指示它们包含什么类型的数据。例如，包含人名的变量可以称为 "first_name"，而包含日期列表的变量可以称为 "dates"。最后，重要的是避免使用 Python 关键字作为变量名。关键字是在 Python 中具有特殊含义且不能用作标识符的单词。例如，“print”是一个关键字，因此你不应该将其用作变量名。

### 常量变量

一个永不改变的常量值被赋给变量。这与标准变量在几个方面有所不同。首先，必须使用大写字母来标识常量变量。其次，如果你尝试修改其值，编译器会产生错误。

即使这个概念最初让你困惑，你也有几个理由可能想要使用常量变量。代码中创建了一个视觉区别，以便人们更容易找到常量变量。如果你在一个函数中有很多变量，这尤其有用。你也可以使用常量值来解释为什么变量的值永不改变。例如，你可以包含一个指示玩家当前等级的常量变量。这使得人们更容易理解该值代表什么，而无需阅读文件的全部内容。





## Python 中正确的变量格式选项有哪些？

### 临时变量

临时变量是指仅在单个函数上下文中存在的变量。当你希望在一个函数中使用一个值，然后在同一程序的另一个函数中使用另一个值时，会经常使用临时变量。例如，你可能有一个接受半径并计算圆表面积的函数。虽然你可以使用计算圆周长的函数中的半径，但这两个函数使用不同的值且用途不同。

为避免混淆，请勿在单个函数中为多个变量使用相同的名称。相反，应使用描述性名称，明确表明该值仅为临时值。临时变量仅在函数作用域内有效。这意味着函数结束后，临时变量将不再可访问。这可能导致错误，因此在访问前请务必检查临时变量是否仍然有效。

### 仅变量名

你可以定义一个仅接受“无”或“null”值的变量。虽然这看起来似乎是一种毫无意义的创建变量的方式，但它有几种应用。首先，你可以使用它来创建一个空变量。如果你想给变量赋值但没有值，或者根本不想赋值，这尤其有用。你也可以通过使用一个不包含任何值的变量来检测变量是否已被赋值。如果你想运行多个测试，但仅在变量未赋值时运行第一个测试，这将很有帮助。需要注意的是，在使用变量之前必须先为其赋值；否则，Python 会将其视为错误。

### 零与一：None 和 Null

**None** 和 **null** 都表示值的缺失。主要区别在于 null 在比 none 更多的情况下被允许。你可以给变量赋值为“无”，因为 Python 认为这是“无”的拼写错误。虽然这看起来可能是一个微不足道的区别，但它非常有用。两者的主要区别在于，变量可以被赋值为“null”，但不能被赋值为“无”。这意味着你不能在某些函数中使用包含“无”的变量。最明显的例子是“if”语句。如果你尝试在包含“无”的变量中用于“if”语句，将会得到一个错误。

最后，变量命名约定、常量变量和临时变量都是变量赋值的重要方面。虽然从技术上讲，任何名称都可以用作变量名，但遵循命名约定有助于使代码更易读。以下页面包含使用 Python 变量的速查表指南。

## Python 变量格式约定参考速查表

在 Python 中，变量是存储几乎任何类型数据值的容器。在使用 Python 变量时，有几个需要注意的事项和禁忌。

- 在使用变量之前，必须先为其赋值。这看似不言而喻，但却是一个常见的错误。如果你尝试在赋值之前使用变量，将会收到错误。
- 其次，为变量赋予有意义的名称。这将使你和其他人更容易阅读和理解代码。
- 第三，确保你了解正在使用的数据类型。Python 是一种动态类型语言，这意味着变量的数据类型不需要显式声明。然而，这也意味着很容易意外使用错误的数据类型。例如，如果你正在处理数字，可能会尝试在它们上使用字符串方法，这将导致错误。
- 第四，避免在变量名中使用 Python 关键字。Python 有一组用于特定目的的保留关键字。如果你将这些名称之一用作变量名，将会收到错误。
- 最后，变量名中不应使用特殊字符。这包括 @、#、&、$ 等符号。虽然从技术上讲可以使用这些字符，但最好避免使用它们以防止潜在错误。

| 使用变量的规则 | 不良示例 | 良好示例 |
|---|---|---|
| 必须为单个单词 | >>> my_var = 'Powerful'<br>>> My_Var = 'Powerful'<br>>> MY_VAR = 'Powerful' | >>> var = 'Powerful'<br>>> my_var = 'Powerful' |
| 只能使用字母、数字和下划线 (_) 字符 | >>> %$@var = 'Powerful' | >>> var3 = 'Powerful'<br>>> my_var_3 = 'Powerful' |
| 不能以数字开头 | >>> 20_var = 'Powerful'<br>>> 20 var = 'Powerful' | >>> var_20 = 'Powerful' |
| 避免变量名以下划线 (_) 开头 | >>> var = 'Powerful'<br>>> var = 'Powerful'<br>>> VAR = 'Powerful' | >>> var = 'Powerful' |
| 大写和小写字母被视为两个不同的变量名 | >>> Var = 'Powerful'<br># Is different from:<br>>> var = 'Powerful'<br># Or<br>>> VAR = 'Powerful'<br>>> Var = 'Powerful' | 保持变量名的大小写一致 |

## Python 的运算符有哪些，它们的作用是什么？

运算符是任何编程语言中的特殊字符或单词，用于指示计算机执行特定的数学或逻辑运算。这些运算符经常用于条件语句中，以根据比较结果控制执行流程。

![](img/bdd1ba3c6a67f9d828f318e582ba649c_11_0.png)

### 算术运算符

算术运算符表示数值，用于对一个或多个数字执行数学运算。Python 编程语言中有五种常用的算术运算符。加法运算符用于将两个数字合并（相加）。减法运算符是将一个数字减去另一个数字的操作。使用乘法运算符将两个数字相乘。使用除法运算符将一个数字除以另一个数字。取模运算符确定除法的余数。

### 赋值运算符

赋值运算符用于将值赋给变量或表达式。赋值运算符既用于算术表达式，也用于非算术表达式。例如，在算术表达式中，赋值运算符不会更改表达式的值。在非算术表达式中，赋值运算符会更改表达式的值。表达式 x = x + 1; 不会更改 x 的值，它会用 x + 1 的新值覆盖 x。

然而，在非算术表达式中，变量的值会发生变化。假设 x = "Sam"；变量 x 现在是一个字符串。如果我们使用表达式 x = x * 2 或 (x *= 2)，变量 x 的值 "Sam" 将被加倍。也就是说，表达式中的变量 x 现在将是 "SamSam"。

### 位运算符

位运算符用于操作位。位运算符作用于 1 位、2 位或 4 位的数字。整数和浮点数都可以与位运算符一起使用。字符串也可以与位运算符一起使用，但结果不太有意义。例如，位运算符可用于切换值中的特定位、从值中提取特定位，或将特定位设置为特定值。这些运算符可用于单个位或一组位。当你有一个表示某种数据的值，并且只想提取或操作该数据的子集时，它们特别有用。位运算符包括：与 (&)、与非 (&~)、或 (|)、或异或 (|~)、异或 (^)、取反 (+)、符号 (-)。本书后面将详细介绍位函数。

### 逻辑运算符

逻辑运算符用于布尔逻辑。逻辑运算符用于确定给定表达式的布尔值是真还是假。在 Python 编程语言中，三种最常见的逻辑运算符是 "and"、"not" 和 "or"。逻辑运算符用于将多个条件合并为单个测试。如果两个条件都为真，"and" 运算符返回真，而 "or" 运算符在任一条件为真时返回真。"not 运算符"反转条件的布尔值，因此如果条件最初为 True，应用 not 运算符后将被评估为 False。

### 比较运算符

在 Python 中，比较运算符用于比较值。最常见的运算符是大于 (>) 和小于 (<) 运算符。根据比较结果，这些运算符将返回布尔值 True 或 False。

等于 (==) 运算符也很常见，如果等式两边的值相同，则返回 true。不等于 (!=) 运算符在两边值不同时返回 true。

还有大于等于 (>=) 和小于等于 (<=) 运算符。这些运算符比较两个值，并根据左侧是否大于或等于 (>=)，或小于或等于 (<=) 右侧来返回布尔结果。

### 标识与成员运算符

除了标准比较运算符外，Python 还支持 "is" 和 "is not" 运算符。is/is not 运算符称为成员和标识运算符，在逻辑操作期间返回布尔值。"is" 运算符用于确定两个变量是否引用同一个对象，而 "is not" 运算符用于确定两个变量是否引用不同的对象。在 Python 编程中，成员运算符和标识运算符允许你在将变量插入程序之前根据严格标准检查它们，从而使程序运行更高效。





## Python 数学运算符参考表

运算符用于对变量和值执行操作。运算符是任何编程语言的基础。在 Python 中，我们可以使用多种不同的运算符。在 Python 中编码时，记住运算符优先级很重要。就像数学中的运算顺序 P.E.M.D.A.S. 一样，Python 在优先级顺序方面也遵循类似的格式。例如，对于以下表达式：

```
Var x = (4**2) * 2 - 6
Var x = 58
```

- 1. 消除括号，通过相乘括号内的值得到 **8**。
- 2. 找到 **8** 的 **2nd 次方** 指数值，结果为 **64**。
- 3. 然后从 **6** 中减去得到的值，最终答案为 **58**。

| 运算符 | 语法 | 基本含义 | Python 中的操作示例 |
|---|---|---|---|
| ** 指数 | x**y (x 的 y 次方) | 指数函数，其左参数为底数，右参数为指数。 | >> 2 ** 4 # OUTPUT: >> 16 |
| % 取模/余数 | x % y (X/Y 的余数) | 返回一个数字（被除数）不能被另一个数字（除数）完全整除时的余数。 | >> 22 % 5 # OUTPUT: >> 2 |
| // 整除 | x // y | 返回结果（被除数）的整数值，但不返回余数。它执行不向上取整商，也不向上或向下取整该数值的除法。 | >> 20 // 7 # OUTPUT: >> 2 |
| / 除法 | x / y | 返回一个数字（被除数）被另一个数字（除数）除后的数值及其小数部分。 | >> 20 / 7 # OUTPUT: >> 2.8 |
| * 乘法 | x * y | 返回变量表达式的乘积值 | >> 3 * 4.5 # OUTPUT: >> 13.5 |
| - 减法 | x - y | 用左操作数减去右操作数 | >> 5 - 2 # OUTPUT: >> 3 |
| + 加法 | x + y | 将两个操作数相加 | >> 2 + 2 # OUTPUT: >> 4 |

## Python 比较运算符参考表

比较是任何程序的基本组成部分。你编写的几乎每个程序都会涉及某种值比较。在处理数据时，比较不同变量的值以查看它们是否相等、小于另一个值、大于另一个值或介于两者之间是很有用的。比较运算符可帮助你完成此任务。

Python 关系运算符比较两个操作数的值，并根据条件是否满足返回 True 或 False。我们有六种这样的运算符，包括但不限于：小于、大于、小于或等于、大于或等于、等于和不等于。

| 运算符 | 基本含义 | Python 中的操作示例 |
|---|---|---|
| > 大于 | 大于运算符，用 > 表示，检查左值是否大于右值。 | `>>> 6 > 3`<br>`# 输出：`<br>`>> True` |
| < 小于 | 它检查左值是否小于右值。 | `>>> 3 < 6`<br>`# 输出：`<br>`>> True`<br>`>>> 4 < 4`<br>`# 输出：`<br>`>> False` |
| <= 小于或等于 | 仅当左值小于或等于运算符右侧的值时才返回 True。 | `>>> a = 2`<br>`>>> c = a >= 2`<br>`# 输出：`<br>`>> True` |
| >= 大于或等于 | 仅当左值大于或等于右值时，此运算符才返回 True。 | `>>> 3.14 > pi`<br>`# 输出：`<br>`>> False` |
| == 等于 | 如果运算符两侧的值相等，则等于运算符返回 True。 | `>>> 6 == 6`<br>`# 输出：`<br>`>> False` |
| != 不等于 | 如果运算符两侧的值不相等，则返回 True。 | `>>> 3 != 3.0`<br>`# 输出：`<br>`>> False` |

## Python 赋值运算符参考表

迄今为止我们学习的运算符一次只能处理一个变量。当我们需要在多个地方使用同一个变量时，需要将其赋值给另一个变量以供重用。这就是赋值运算符的作用。因为它们一次性将值绑定到变量，赋值运算符也被称为赋值运算符或绑定运算符。例如，如果我们有一个名为 x 且值为 5 的变量，可以使用赋值运算符 (=) 更改 x 的值，并让变量保留该新值，而不是直接将 x 的值从 5 改为 10。这不仅使你的代码更易读、更有条理，还有助于避免错误。

| 运算符 | 语法 | 翻译为 | 基本含义 |
|---|---|---|---|
| = 赋值 | a = 7 b = 2 | >>> a = 7 >>> b = 2 | 将值 7 赋给变量，将值 2 赋给变量 |
| += 加且赋 | a += b | >>> a = 7 >>> b = 2 >>> a += b >>> a 9 | 向变量 a 加 2。然后将新值赋给左侧表达式 (a)。 |
| -= 减且赋 | a -= b | >>> a = 9 >>> b = 2 >>> a -= b >>> a 7 | 从变量 a 减去 2。然后将新值赋给左侧表达式 (a)。 |
| *= 乘且赋 | a *= b | >>> a = 7 >>> b = 2 >>> a *= b >>> a 14 | 将变量 a 乘以 2。然后将新值赋给左侧表达式 (a)。 |
| /= 除且赋 | a /= b | >>> a = 7 >>> b = 2 >>> a /= b >>> a 3.5 | 将左侧值除以右侧值。然后将其赋给左侧表达式。 |
| %= 取模且赋 | a %= b | >>> a = 7 >>> b = 2 >>> a %= b >>> a 1 | 返回将左操作数除以右操作数的余数。然后将其赋给左侧表达式。 |
| //= 向下取整除且赋 | a //= b | >>> a = 7 >>> b = 2 >>> a //= b >>> a 3 | 将左侧值除以右侧值并返回整数。然后将其赋给左侧表达式。 |
| **= 指数且赋 | a **= b | >>> a = 7 >>> b = 2 >>> a **= b >>> a 49 | 使用操作数进行指数运算（幂）并将值赋给左操作数 |
| &= 按位与赋值 * | a &= b | >>> a = 6 >>> b = 2 >>> a &= b >>> a 2 | 对操作数执行按位与运算并将值赋给左操作数 |
| |= 按位或赋值 * | a |= b | >>> a = 6 >>> b = 2 >>> a |= b >>> a 6 | 对操作数执行按位或运算并将值赋给左操作数 |
| ^= 按位异或赋值 | a ^= b | >>> a = 6 >>> b = 2 >>> a ^= b >>> a 4 | 对操作数执行按位异或运算并将值赋给左操作数 |
| >>= 按位右移且赋 | a >>= b | >>> a = 6 >>> b = 2 >>> a >>= b >>> a 1 | 对操作数执行按位右移运算并将值赋给左操作数 |
| <<= 按位左移且赋 | a <<= b | >>> a = 6 >>> b = 2 >>> a <<= b >>> a 24 | 对操作数执行按位左移运算并将值赋给左操作数 |

## Python 按位运算符参考表

在编程语言中，按位运算是一组对一组变量执行特定按位操作的函数。按位运算用于在两个二进制数之间执行数学运算，例如逻辑 AND 和 OR，或执行简单的计算，如减法。Python 支持的按位运算符为 ‘&’、‘|’、‘^’ 和 ‘~’

| 运算符 | 语法 | 基本含义 | Python 中的操作示例 |
|---|---|---|---|
| & 按位与 | a & b | 如果两个位都为 1，则返回 1，否则返回 False 或 0 | `>>> a = 10`<br>`>>> b = 11`<br>`>>> a & B`<br>`>>> print(a)`<br>`# 输出：`<br>`>>> 10 # 1010 的值为 10` |
| \| 按位或 | `x \| 2` | 如果其中一位为 1，则返回 1，否则返回 False 或 0 | `>>> a = 10`<br>`>>> b = 11`<br>`>>> a \| B`<br>`>>> print(a)`<br>`# 输出：`<br>`>>> 11 # 1011 的值为 11` |
| ^ 按位异或 | x ^ 2 | 如果一位为 1 且另一位为 0，则返回 1，否则返回 False 或 0 | `>>> a = 10`<br>`>>> b = 11`<br>`>>> a ^ B`<br>`>>> print(a)`<br>`# 输出：`<br>`>>> 1 # 0001 的值为 1` |
| ~ 按位非 | x ~ 2 | 返回数字的反码。 | `>>> a = 10`<br>`>>> ~a`<br>`>>> -a`<br>`>>> ~a`<br>`>>> print(a)`<br>`# 输出：`<br>`>>> -11 # ~1011 的值为 ~11，即 10 的反码。` |

## Python 身份和成员运算符参考表

Python 还有一些特定的语言运算符，例如身份运算符或成员运算符。如下所示。

### 身份运算符

身份运算符是 Python 中的 "is" 和 "is not" 运算符。它用于确定两个值（或变量）是否位于内存的同一部分。两个等价的变量不一定意味着它们是相同的。

### 成员运算符

成员运算符，例如 `in` 和 `not in`，用于确定某个值或变量是否是序列（字符串、列表、元组、集合或字典）的一部分。

| 运算符 | 操作 | 基本含义 | Python 中的操作示例 |
|---|---|---|---|
| 身份运算符 | is | 如果操作数相同（引用同一对象），则返回 True | >>> x = 7 >>> y = 7 >>> print (x is not y) # 输出: False # 因为 x 等于 y |
| 身份运算符 | is not | 如果操作数不同（不引用同一对象），则返回 True | |
| 成员运算符 | in | 如果在序列中找到值/变量，则为 True | >>> x = "Hi Thomas" >>> y = {'1':'a','2':'b'} >>> print ('H' in x) # 输出: True |
| 成员运算符 | not in | 如果在序列中未找到值/变量，则为 True | # >>> 变量 X 中存在字符串 H |




## Python 逻辑运算符参考表

Python 是一种动态编程语言，内置了对布尔逻辑的支持。布尔逻辑是计算机科学的一个分支，研究可真可假的命题或陈述。

在本速查表中，你将了解 Python 逻辑运算符及其使用方法。我们可以使用这些运算符组合代码中的各种条件，并根据这些条件执行特定操作。逻辑运算符用于测试语句的真值或条件。它们都有不同的用法和含义，我们将在下文中逐一介绍。

| 运算符 | 语法 | 基本含义 | Python 中的操作示例 |
|---|---|---|---|
| and | A and B | 仅当两个操作数都为真时返回 True | >>> a = True<br>>> b = False<br>>> print('a and b are', a and b) |
| or | A or B | 只要任一操作数为真就返回 True | >>> print('a or b is', a or b)<br>>> print('not a is', not a) |
| not | Not A | 如果操作数为真则返回 False（对操作数取反） | # 输出：<br># a and b are False<br># a or b is True<br># not a is False |

## “and”、“or”和“not”运算符的真值表

| A | B | A and B |
|---|---|---|
| True | True | True |
| True | False | False |
| False | True | False |
| False | False | False |

| A | B | A or B |
|---|---|---|
| True | True | True |
| True | False | True |
| False | True | True |
| False | False | False |

| A | Not A |
|---|---|
| True | False |
| False | True |

## 什么是 Print 和 Output 函数？为什么我们需要它们？

Python 有许多可用于从程序中输出数据的函数。这些函数被称为输出函数，用于在屏幕上打印信息、格式化数据、接受用户输入以及确定字符串的长度。

### Python print() 函数

print 函数是 Python 中最常见的输出函数。它接收一个变量并将其打印到屏幕上，无论该变量是字符串、数字还是另一个变量。如果你想打印一整列数字或字符串，可以使用带有不同参数的多个 print 函数。

Python 还有一种将变量作为文本打印的特殊语法。为此，我们用引号将变量括起来，并在其后添加一个逗号。这被称为“字符串插值”。例如：`print("Hello world.")`

### Python input() 函数

input 函数是一种从用户读取数据的函数。它可用于读取数字、文本或用户想要输入程序的任何其他类型的信息。input 函数有两种用法：

编写代码时，你可以使用 input 函数提示用户输入。这将暂停你的程序，直到你按下 ENTER 或 RETURN。

```
>>> input()  # enter your name here
```

第一行代码将提示用户“Enter your name here”。第二行将把用户输入的值存储到 name 变量中。这样你就可以在程序后面通过调用运算符 () 调用它来使用这个值。

你也可以在表达式中将 input() 函数与另一个变量一起使用。例如：x = 10 + input(“Press enter to continue…”)

![](img/bdd1ba3c6a67f9d828f318e582ba649c_19_0.png)

## 什么是 Print 和 Output 函数？为什么我们需要它们？

### format() 函数

顾名思义，format 函数是一个帮助格式化任意变量输出的函数。format 函数可用于转换数据类型、更改字符串大小写、打印数字等。其中一些功能在其他编程语言中也有，但 Python 的实现在这方面是最好的之一。例如，如果你有一个数字，希望它在小于 0 时以红色显示，你可以这样做：

```
>>> mynumber = -1
>>> print("I: {0}".format(mynumber))
>>> print("I:")
```

这将在屏幕上打印 "I: "，因为 mynumber 等于 -1，而 {} 是用于显示数字的格式字符串（在这种情况下）。你的格式字符串中也可以使用多个变量，用逗号分隔：

```
>>> mynumber = -1
>>> print("{}, {}, {}".format(mynumber, "#", ":"))
```

Python 中的 format 函数用作另一个函数的参数。它接收一个字符串作为参数，并返回带有相同参数的另一个字符串。另一种理解方式是，format 函数将一个值转换为字符串。然后将该字符串作为参数传递给另一个函数或程序。format 函数可用于执行各种任务，例如创建数据类型标签、在代码中插入缩进，以及将值从一种类型转换为另一种类型。

用于转换值的方法由作为参数传递的对象类型决定。如果你输入数字或字符串对象，将显示原始值。如果你提供一个元组对象，每个元素将按有序列表显示；如果你提供一个 int 对象，则将显示该 int 对象的整数值；如果你提供一个其类型实现了 __format__() 的对象，则会调用该函数。关于 format 函数的更多内容将在本参考学习手册的后面介绍。

## Python 输出函数参考表

Print 是一个有用的功能，允许你在屏幕上显示文本。Python 包含一些内置输出函数可供选择。`print()` 函数是最基本的，只需将字符串打印到控制台或输出。这对调试很有帮助。另一个是 `str()` 函数，它返回对象的字符串表示。当你想将 int 转换为字符串时，这很有用。第三个函数是 `len()`，它根据你指定的规则格式化字符串。它可以插入空白空格或制表符，并添加诸如宽度和精度之类的新字段。Python 还有大量其他打印函数。有关它们的更多信息可在下面链接的文档中找到。

| 运算符 | 语法 | 基本含义 | Python 中的操作示例 |
|---|---|---|---|
| Print() | print("objects,...") | 输出文本 | >>> message_print = 'Python is awesome'<br>>> print(message_print)<br>>> 输出：<br>>> Python is awesome |
| Str() | str(object...) | 将任意对象转换为字符串 | >>> str(29)<br>>> 输出：<br>>> '29' # 29 is now a string |
| Len() | len()<br>它可以是：<br>• 序列 - 字符串、<br>元组、列表、字节、<br>range<br>• 集合 -<br>字典、集合、<br>冻结集合 | 该函数返回一个整数值，表示字符串、列表或字典中的项目数量。 | >>> newList = ['paul', 'john', 'lisa']<br>>> print(newList, 'length is ', len(newList))<br>>> 输出：<br>>> ['paul', 'john', 'lisa'] length is 3 |
| Format() | format(value,<br>format_spec...) | 格式说明符指定给定值和格式。格式值应根据 format_spec 进行格式化。 | >>> number = 23<br>>> # Format the integer to binary<br>>> binary_number = format(value, 'b')<br>>> print(binary_number)<br>>> 输出：<br>>> 101101 |
| Input() | input(prompt)<br>• prompt（可选）是一个字符串，写入标准输出且不带末尾换行符。 | input 函数从用户获取一行，并将其作为字符串返回。 | >>> favorite_color = input('favorite color: ')<br>>> print('Your favorite color is', favorite_color)<br>>> 输出：<br>>> favorite color: blue<br>>> Your favorite color is blue |

## 如何使用转义字符以及它们为何重要？

转义字符用于改变某些 Python 操作的默认行为。它们总是以反斜杠 (\) 开头，并代表单个字符，例如换行符或引号。它们使用的一个常见示例是在字符串中。如果字符串包含反斜杠字符，那么在打印字符串时，它会被替换为反斜杠后面的字符。在本文中，我们将解释什么是转义字符以及如何使用它们。

![](img/bdd1ba3c6a67f9d828f318e582ba649c_22_0.png)

### 为什么使用转义字符？

当某些字符用于字符串中时，它们具有特殊含义。但如果你想在字符串中插入该字符而不触发其特殊含义，该怎么办？

让我们用一个简单的例子来说明这一点。要定义字符串，我们使用单引号或双引号。假设我们使用单引号定义字符串。第一个单引号标记字符串的开始，第二个标记字符串的结束。考虑我们只想在字符串中包含一个引号的情况。我们应该怎么做？如果我们在字符串中间放一个单引号，Python 会认为这是一个字符串。如果我们在字符串中间放一个单引号，Python 会认为它是字符串的结束，但实际上并不是。要插入这些类型的非法字符，我们需要使用特殊字符，例如反斜杠。

反斜杠 “\” 是 Python 字符串中的特殊字符，也称为“转义”字符。它用于表示某些空白字符，例如 "\t" 表示制表符，"\n" 表示换行，"\r" 表示回车。

### 如何使用转义字符？

转义字符用于改变 Python 解释其后续字符的方式。例如，如果你想告诉 Python 某个字母是字符串的一部分而不是运算符，你会使用转义字符。最常见的转义字符是反斜杠 (\) 字符，它用于多种不同用途：例如，\\ 是表示“反斜杠”的转义字符。在 Python 中，这些字符是：

- \t - 制表符
- \n - 换行符
- \v - 回车（Enter）键
- \\ - 反斜杠

这些只是 Python 中如何使用转义字符的一些示例。下一页的速查表重点介绍了转义函数的一些更常见用途。



## Python 转义字符参考表

在 Python 中，转义字符是具有特定含义或解释的特殊字符，用于改变字符或字符串的正常功能。在 Python 中，转义字符允许我们将不可打印字符、特殊符号或保留关键字插入字符串中，而不会产生歧义或误解。它们用于摆脱或移除某些字符的特殊含义。

假设你有一个变量 'name'，你想把它用作另一个变量的一部分。然而，这个新变量不应被视为 'name'，而应被视为另一个字符串，例如 'first name' 或 'last name'。在这种情况下，你需要用其他字符（如 ^、\、/ 等）对特殊字符 'name' 进行转义，以便 Python 相应地解释它，而不是将其视为单个字符。本速查表将向你展示如何在 Python 中使用转义字符。

| Syntax | Basic Meaning | Examples of Operation in Python |
|---|---|---|
| `\'` | 转义单引号 | `# Escaping single quotes
>>> print('It\'s "This Cheat Sheet"\'s great!')
### OUTPUT:
### I said, 'This Cheat Sheet\'s great.'
| `\"` | 转义双引号 | `# Escaping double quotes
>>> print("It's '"This Cheat Sheet'"s great!")
### OUTPUT:
### I said, "This Cheat Sheet's great."
| `\t` | 插入制表符空格 | `# Letters = Easy\\t1234\\tPython
>>> print(letters)
### OUTPUT:
### Easy 1234 Python
### default tab-size is 8
| `\n` | 换行（换行符） | `# print("This\\nis\\name example")
### OUTPUT:
### This Is
### name example
| `\\` | 插入反斜杠 | `# print("I \\\\ Love \\\\ Python")
### OUTPUT:
### I \\ Love \\ Python
| `\b` | 退格使光标向后移动一个位置 | |
| `r"..." or r'...'` | 原始字符串，忽略转义序列 | `# print(r"This \\is\\another example")
>>> This is another example` |

## Python：字符串与数字的格式化和操作

编程中最常用的两种数据类型是字符串和整数。无论你是开发计算器还是视频游戏，都会用到字符串和数字。因此，了解如何格式化文本和数字以提高可读性至关重要。作为程序员，我们喜欢有序和一致。我们不喜欢垃圾字符、不必要的代码和代码副产品，因此，为了让别人容易理解，我们提高了其他程序员在未来理解你的代码所执行操作的可能性！现在让我们开始学习 Python 的文本和整数格式化功能吧！

![](img/bdd1ba3c6a67f9d828f318e582ba649c_24_0.png)

### 如何格式化字符串

如果你对数据科学感兴趣并且已经决定学习 Python，那么你将需要学习如何分析和操作字符串。在大多数情况下，操作字符串是必需的，因为字符串是你可以输入任何希望在 Python 中处理的数据的媒介之一。创建字符串最简单的方法是将字符放在匹配的单引号、双引号或三引号之间。也可以使用三引号创建字符串，但这种方法需要谨慎使用，因为有些情况下字符串可能会变成转义状态，这可能会对 Python 脚本造成致命影响。接下来几页的速查表列出了在 Python 中格式化字符串的一些最常见方式的示例。

### 如何在 Python 中操作字符串

字符串是 Python 中最常见的数据类型之一。它们是不可变的，这意味着一旦创建就无法修改。字符串可以通过在字符序列周围使用单引号或双引号来创建。每个字符都有一个单独的索引，从 0 开始，每向字符串中添加一个新字符，索引就增加 1。例如，"Hello" 中 'H' 的索引为 0，'e' 的索引为 1，'l' 的索引为 2，'l' 的索引为 3，'o' 的索引为 4，最后一个字符 'l' 的索引为 5。下面展示了在 Python 中操作字符串的不同方式。

- **拼接** - 这仅仅意味着使用 + 运算符连接两个字符串，像这样：'Hello' + 'World'，这将输出 HelloWorld。
- **切片** - 你可以像这样使用方括号对原始字符串进行切片来提取子字符串：myString[4:8]，这将输出 myString[4]（即 Hello）和 myString[5]（即 World）。
- **替换特定字符** - 你可以像这样使用 replace() 方法将字符串中的任意字符替换为另一个字符：myString.replace('a','b')

### 如何在 Python 中格式化数字

在 Python 中格式化数字有很多用途。例如，如果你想在网页上显示一个数字，你可能希望将其格式化为货币。或者，如果你正在创建一个计算某组数据统计信息的程序，你可能希望输出采用特定格式。对数字进行格式化是为了使其更易读。例如，数字 967654321 可以格式化为读作“九亿六千七百六十五万四千三百二十一”或“9.676543e+09”。在 Python 中，你可以以多种方式格式化数字。为此，你可以使用 format() 函数。该函数允许你设置小数位数、符号（正数或负数）以及千位分隔符。format() 函数的语法如下：

```
"Hello {0}, the amount you owe is {1:8.2f}".format("Mark",1899.784)
"Hello Mark, the amount you owe is 1899.78."
```

在这种情况下，参数 0 是文本“Mark”，而参数 1 是浮点数 1899.784。模板字符串是“Hello 0”，你的余额是“1:8.3f”。参数应插入花括号内，花括号只是占位符。在上述示例中，占位符“0”和“1:8.3f”分别代表“Mark”和“1899.784”。format() 的参数是位置参数，因为模板字符串将它们称为 0 和 1。Python 在内部将它们转换为数字，但也可以不带数字地引用它们。在内部，“Mark”被替换为“0”，因为它是第 0 个参数。格式代码“0”不会执行任何额外操作，因为它不包含任何其他格式代码。

参数 1（1899.784）则不是这种情况。这里，“1:8.2f”将 1899.784 代入其位置并执行 8.2f 操作。“f”表示格式中使用的是浮点数。数字（1899.784）必须拥有的宽度或填充由格式中“.”前的空格（8）指定。在此实例中，为 1899.784 分配了至少 8 个空格，包括“.”。在没有对齐选项的情况下，它会被放置在空槽的右侧。（对于字符串，它向左对齐。）“.”后的部分（2）将小数部分（784）截断到指定位数。数字 784 在第 2 位后终止。剩余数字（4）被四舍五入，得到 78。

## 结论

字符串和数字是编程中最常用的两种数据类型。字符串可以以多种方式格式化，而整数主要使用 format() 方法进行格式化。需要正确格式化才能使字符串和数字更易于理解。请记住，Python 为字符串和数字提供了大量格式化选项。这些只是最常见的方法中的几种。

## Python 字符串操作参考表

字符串在 Python 中是不可变的，这意味着你不能更改它们的内容。这也意味着，如果你想操作字符串，必须找到另一种方法。可用于操作字符串的函数取决于你对字符串的需求。你可以反转它们、使用分隔符拆分它们，或者为它们添加前缀和后缀。本文介绍了在 Python 中操作字符串的各种方法，例如查找子字符串、移除字符、添加字符以及更改字符串中的大小写。如果你不熟悉编程或编码术语，不必担心。我们整理了一份字符串操作函数列表及其常见用法。

| Operators | Syntax | Basic Meaning | Examples of Operation in Python |
| :--- | :--- | :--- | :--- |
| [ ] [:] | Mylist[] | 返回列表中的单个项和子序列。 | `# Accessing first and second words in list
>> list = [ 'spam', 'egg', 'bacon', 'lobster']
>> print(list[0:2])
['spam', 'egg']` |
| Slice() | slice(start, stop, step) | 返回一个切片对象，仅包含指定范围内的元素。 | `# Get slice object to slice the phrase 'Python Cheat'
>> phrase = 'Python Cheat Sheet is awesome'
>> print(phrase[0:6])
Python
>> print(phrase[sliced_phrase])
### OUTPUT:
Python Cheat` |
| upper() lower() | string.upper() string.lower() | 返回给定字符串的大写形式和小写形式。 | `# Convert lower and upper cases
>> example = "make this uppercase"
>> print(example.upper())
MAKE THIS UPPERCASE
>> print(example.lower())
make this lowercase
>> MAKE THIS UPPERCASE!
>> make this lowercase` |
| isupper() islower() | string.isupper() string.islower() | 根据字符串中的字母是否全部为大写或小写，返回 True 或 False。 | `>> string = 'FOR EXAMPLE'
>> print(string.isupper())
True
>> print(string.islower())
False
### OUTPUT:
>> True
>> False` |
| startswith() endswith() | str.endswith() [start,end] | 如果字符串从开头开始包含指定值或以后缀结尾，则返回 True；否则返回 False。 | `>> message = 'love me some Python'
>> # Check if the message ends with fun
>> print(message.endswith('fun'))
>> print(message.startswith('love'))
### OUTPUT:
>> True
>> True` |





| 运算符 | 语法 | 基本含义 | Python 中的示例表达式 |
| :--- | :--- | :--- | :--- |
| join() | `string.join(iterable)` | 该方法连接可迭代对象（列表、元组、字符串）的所有元素 | `>>> elem1 = "sam"`<br>`>>> elem2 = "1234"`<br>`# each element of elem2 is separated by elem1`<br>`>>> print(elem1.join(elem2))`<br>`1sam2sam3sam4`<br>`# OUTPUT: 1 join element 2: 1sam2sam3sam4` |
| split() | `str.split(separator, maxsplit)` | 在指定的分隔符处拆分字符串，并返回一个字符串列表。 | `>>> phrase = "I Love Python"`<br>`>>> print(phrase.split())`<br>`['I', 'Love', 'Python']`<br>`>>> eggs = "Eggs, Waffle, Bread"`<br>`>>> eggs.split(", ")`<br>`['Eggs', 'Waffle', 'Bread']`<br>`# OUTPUT: ['I', 'Love', 'Python']`<br>`>>> print(eggs.split(','))`<br>`>>> ['Eggs', ' Waffle', ' Bread']` |
| rjust() [ljust()] | `string.rjust(width[, fillchar])`<br>- width = 给定字符串的宽度。<br>- fillchar = 用于填充字符串剩余宽度的字符。 | 右对齐或左对齐文本。 | `>>> name = 'cat'`<br>`>>> eggs = 6`<br>`>>> fillchar = '/'`<br>`# Print right justified string`<br>`>>> print(f"{name:rjust(10, fillchar)}")`<br>`# OUTPUT: //////cat`<br>`# Notice 3 slashes are added to fill in the missing 3 spaces to account for width 4` |
| strip() [rstrip() [lstrip()]] | `string.strip([chars])` | 移除所有空白字符。 | `>>> message = ' This cheat Sheet is awesome '`<br>`# Remove leading and trailing whitespace`<br>`>>> print("Message:", message.strip())`<br>`# OUTPUT: This cheat Sheet is awesome` |
| 拼接 | 使用 + | | `>>> 'Mark' + 'Smith'`<br>`# OUTPUT:`<br>`>>> 'MarkSmith'` |
| 拼接 | 将两个字符串字面量放在一起 | 将两个或多个字符串合并为一个。 | `>>> 'Mark' 'Smith'`<br>`# OUTPUT:`<br>`>>> 'MarkSmith'` |
| 拼接 | 使用括号 | | `>>> s = ('John'`<br>`... 'Smith')`<br>`# OUTPUT:`<br>`>>> 'JohnSmith'` |
| 复制 | 使用乘号 | 使用给定的数量复制字符串 | `>>> 'Cheat Sheet' * 3`<br>`# OUTPUT:`<br>`>>> 'Cheat SheetCheat SheetCheat Sheet'` |

## Python 格式化字符串参考表

在 Python 中处理字符串时，你必须了解如何对它们进行格式化。你可能需要以特定的格式显示数字，或者添加引号、撇号、破折号等特殊字符。在这种情况下，格式化字符串就至关重要。字符串格式化也称为字符串插值或字符串格式化。

字符串是 Python 中的字符序列。例如，"cat" 这个单词就是由三个字符 c、a 和 t 组成的字符串。可以对字符串进行格式化，以改变它们在视觉上的呈现方式。为此，我们必须在格式代码外面使用双引号。本速查表将向你展示如何使用特殊字符在 Python 中格式化字符串。

| 运算符 | 语法 | 基本含义 | Python 中的示例表达式 |
| :--- | :--- | :--- | :--- |
| str.format() | `str.format()` | 将对象传入 format() 函数以进行字符串插值。 | `>>> name = "Cheat Sheet"`<br>`>>> print("Hello, {0}".format(name))`<br>`# OUTPUT:`<br>`>>> Hello, Cheat Sheet` |
| f-string 格式化字符串字面量 | `f'string {expression}'` | 提供一种最简语法，用于在字符串字面量中嵌入表达式。 | `# f' stores the values of both the phrase and declare variables`<br>`>>> phrase = "Python Cheat Sheet"`<br>`>>> declare = "Awesome"`<br>`>>> print(f'This {phrase} is {declare}!')`<br>`# OUTPUT:`<br>`>>> This Python Cheat Sheet is Awesome!` |
| expandtabs() | | 将字符替换为空白（制表符）。 | `>>> str = "love\t12345\tpython"`<br>`>>> tabsize is set to 2:`<br>`>>> print("Tabsize 2:", str.expandtabs(2))`<br>`# OUTPUT:`<br>`>>> Tabsize 2: love 12345 python`<br>`>>> tabsize is set to 4:`<br>`>>> print("Tabsize 4:", str.expandtabs(4))`<br>`# OUTPUT:`<br>`>>> Tabsize 2: love 12345 python`<br>`>>> Tabsize 4: love 12345 python` |

## Python 格式化数字参考表

说到数据和统计，数字至关重要。在程序中，数字可以呈现各种各样的形态和含义。在 Python 中有多种格式化数字的方法，可以让它们更易读。Python 中的“format”函数可用于格式化数字。format 函数允许你自定义数字在输出中的显示方式。你可以用它来显示小数点左侧特定位数的数字，或者以科学记数法或指数格式显示数字。继续阅读本文，了解如何使用“format”函数。

| 运算符 | 基本含义 | Python 中的示例表达式 |
|---|---|---|
| `{:.2f}` | 格式化浮点数保留 2 位小数（精度运算符） | `>>> print('{:.2f}'.format(3.14259))`<br>`>>> 3.14 # OUTPUT` |
| `{:+.1f}` | 格式化浮点数并带正号 | `>>> print('{:+.1f}'.format(3.14259))`<br>`>>> +3.1 # OUTPUT` |
| `{:-.3f}` | 格式化浮点数并带负号 | `>>> print('{:-.3f}'.format(-3.14259))`<br>`>>> -3.143 # OUTPUT` |
| `{:0f}` | 将浮点数格式化为整数（精度运算符） | `>>> print('{:0f}'.format(6.5))`<br>`>>> 6 # OUTPUT` |
| `{:0>2d}` | 用零填充数字（左填充，宽度 2） | `>>> print('{:0>2d}'.format(3))`<br>`>>> 03 # OUTPUT` |
| `{:x<4d}` | 用 x 填充数字（右填充，宽度 4） | `>>> print('{:x<4d}'.format(3))`<br>`>>> 3xxx # OUTPUT` |
| `{:,}` | 使用逗号分隔符的数字格式 | `>>> print('{:,}'.format(13589965))`<br>`>>> 13,589,865 # OUTPUT` |
| `{:.2%}` | 格式化百分比 | `>>> print('{:.2%}'.format(29))`<br>`>>> 25.00% # OUTPUT` |
| `{:.2e}` | 指数记数法，小数点后保留指定位数。 | `>>> print('{:.2e}'.format(3563))`<br>`>>> 3.60e+03 # OUTPUT` |
| `{:11d}` | 右对齐（默认，宽度 11） | `>>> print('{:11d}'.format(156))`<br>`>>> 156 # OUTPUT` |
| `{:<11d}` | 左对齐（宽度 11） | `>>> print('{:<11d}'.format(156))`<br>`>>> 156 # OUTPUT` |
| `{:^11d}` | 居中对齐（宽度 11） | `>>> print('{:^11d}'.format(156))`<br>`>>> 156 # OUTPUT` |

## Python 中的 If、Elif、Else 流程图

条件语句 **if**、**else** 和 **elif** 用于控制 Python 中的代码执行。这些语句可以以多种方式使用，但它们的主要目的是在运行较大程序的不同部分之前验证条件。根据这些条件选择要运行哪段代码，既能帮你节省时间，也能让你对程序的运行方式有更多掌控。因此，它们在各种编程语言中都很常见。

“**if**”语句通常用于判断某个条件是真还是假。如果条件为真，执行会继续进入后续语句；如果条件为假，执行会在“**if**”之后的第一个语句处终止。“**elif**”语句使你能够同时测试多个条件。“**else**”语句用于在没有其他条件被满足时执行多个代码块中的一个。它通常跟在 **if/else** 或 **elif/else** 组合之后使用。“**else**”语句后面应跟一个冒号（:）。

“**if**”语句是 Python 条件语句中最基本的一种，当你只想根据单个条件执行某一段代码时，就应该使用它。而 **if/else/elif** 结构则更为复杂，因为它们要求你在决定运行哪段代码之前依次检查多个条件。因此，当你需要比单独一个“**if**”所能表达的更复杂的行为时，建议将一个“**if**”与 **elif** 或 **else** 语句组合使用。下面的流程图解释了常规的 **if** 语句。

### Python 中的 if...elif...else 表达式流程图

![](img/bdd1ba3c6a67f9d828f318e582ba649c_30_0.png)

图 2.0 -（可视化条件流程图）

## Python 中的 For 循环流程图

如果你熟悉其他编程语言中的条件语句，你会认出 Python 中基本的 for 循环。for 循环用于逐个遍历一组值。在最基本的形式中，代码如下所示：

```
>>> for (target) in range (iterator):
... block of code
```

第一个值被赋给变量“iteration”，第二个值被赋给变量“value”，依此类推。因此，操作如下所示：

```
>>> for i in range(10):
... print(i)
```

语法看起来很简单直接，但与其他编程语言中的条件语句相比，存在一些细微的差别。for 循环是将变量的当前值与给定条件进行比较，而不是比较两个变量并对结果求值。如果条件满足，迭代次数就增加 1。然而，如果条件为假，迭代次数保持为 0。请记住，这并不总是意味着迭代次数将为零！它只是意味着没有更多的值可供迭代，迭代将结束，并且该值会被重置为零。在尝试模拟无限循环而又不真正创建无限循环时，这一点可能很有用。

要提前退出循环，请使用 break 语句。假设你想知道每个数字在列表中出现多少次。你可以通过构造一个简单的循环来实现：

```
>>> for x in [1, 2, 3, 4, 5]:
... # Perform some action on x
... # Determine whether x is already at the end.
... if x == 4: break
... print(x)
```

这个示例输出：1 2 3 4。即使值是 5，Python 也只会计数四次。这是因为 break 语句被设置为值 4。当达到值 4 时，循环就终止了。接下来的两页是速查表，更详细地介绍了如何在 Python 中使用 for 循环条件语句。

![](img/bdd1ba3c6a67f9d828f318e582ba649c_31_0.png)

图 3.9 - 带有 Python 函数的 For 循环条件流程图





## Python 控制流参考表

在 Python 中，控制流是决定程序必须完成哪些任务以及完成顺序的逻辑。控制流语句通过测试条件或改变执行顺序来指导程序执行。控制流语句、控制关键字和分支语句是这些的其他名称。控制流语句允许我们改变代码执行的正常顺序。它们会根据某个条件是否满足，在执行期间导致程序跳转到不同的位置。Python 提供了以下控制流语句。

| 语句 | 语法 | 基本含义 | Python 示例表达式 |
| :--- | :--- | :--- | :--- |
| `if statement` | `if test expression: Body of if` | 求值测试表达式，仅当测试表达式为 True 时才执行 if 的主体。 | `>>> num = 5
>>> if num > 0:
...     print(num, "is a positive number.")
...     print("Good job!")
...
### Output:
5 is a positive number.
Good job!` |
| `if...else statement` | `if test expression: Body of if
else: Body of else` | 对测试表达式求值，并执行 if 主体或 else 主体中的一个。如果测试表达式为 True，则执行 if 主体；如果测试表达式为 False，则执行 else 主体。 | `>>> num = -5
>>> if num >= 0:
...     print("Positive or Zero")
... else:
...     print("Negative number")
...
### Output:
Negative number` |
| `if...elif...else statement` | `if test expression: Body of if
elif test expression: Body of elif
else: Body of else` | 在 if...elif...else 中，if 查找条件。它执行紧随第一个为真的条件之后的代码块。如果所有条件都为假，则执行 else 主体。 | `>>> num = 5.2
>>> if num > 0:
...     print("Positive number")
... elif num == 0:
...     print("Zero")
... else:
...     print("Negative number")
...
### Output:
-5.2 is a negative number.` |
| `for...in` | `for val in sequence: Body of for` | 每次 `for` 循环运行时，序列中的项会被赋给迭代变量。循环持续进行，直到到达序列的最后一项。for 循环的主体是缩进的，并针对序列中的每一项运行。 | `>>> numbs = [6, 5, 3, 8, 2, 5, 11]
>>> val = 0
>>> for val in numbs:
...     sum = sum + val
...
>>> print("The sum is", sum)
...
### Output:
The sum is 35` |
| `range()` | `range(val)
range(start, stop[, step])
list(range(val))` | range 函数可用于生成一组数字。range 函数可以接受一个、两个或三个参数：
start：序列的起始数字。
stop：生成数字直到（但不包括）此数字。
step：序列中每个数字之间的差值。
如果未指定 step，默认值为 1。 | `>>> print(range(5))
>>> print(list(range(5)))
>>> print(list(range(1, 5)))
>>> print(list(range(0, 10, 2)))
...
### Output:
range(0, 5)
[0, 1, 2, 3, 4]
[1, 2, 3, 4]
[0, 2, 4, 6, 8]
>>> 2, 5, 11, 14
### every 3 steps

## 控制流参考表（续）

| 运算符 | 语法 | 基本含义 | Python 示例表达式 |
| :--- | :--- | :--- | :--- |
| `for...range(...)` | `for val in range of sequence length: loop body` | 在 Python 中，我们可以使用 range() 函数遍历数字。它默认从 0 开始生成数字，并使用 len() 默认将序列索引递增 1。 | `>>> food = ["pizza", "soup", "burger"]
>>> for i in range(len(food)):
>>>     print("I like", food[i])
### OUTPUT:
>>> I like pizza
>>> I like soup
>>> I like burgers` |
| `for...else` | `for val in sequence: loop body else: body of else` | for 循环可以与 else 块一起使用。如果 for 循环遍历了序列中的所有项，则执行 else 块。如果循环的项序列为空，则执行 else 部分。 | `>>> digits = [0, 1, 2]
>>> for i in digits:
>>>     print(i)
>>> else:
>>>     print("That is all the items.")
### OUTPUT:
>>> 0
>>> 1
>>> 2
>>> That is all the items.` |
| `for...else...break` | `for val in sequence: loop body break loop body else: body of else` | for-else 语句和 break 关键字可以一起使用，仅在 break 语句未执行时才在序列中搜索某个项。 | `>>> name = "John's"
>>> marks = {"John": 85, "Sam": 44}
>>> for student in marks:
>>>     if student == name:
>>>         print(marks[student])
>>>         break
>>> else:
>>>     print("No entry with that name found.")
### OUTPUT:
>>> No entry with that name is found.` |

## 在 Python 中导入模块的简单指南

### 什么是 Python 模块？

Python 是一种多功能的编程和脚本语言。您可以将模块导入 Python 脚本以保持代码井井有条。您将能够访问模块中的函数和变量，而无需在每次需要脚本中的信息时都进行数小时的复制粘贴工作。我们将向您展示如何导入 Python 模块。我们还将向您展示模块的使用方法，以便您知道何时使用它们以及何时不使用。

![](img/bdd1ba3c6a67f9d828f318e582ba649c_34_0.png)

Python 代码通常存储在以 ".py" 结尾的文件中。当您导入模块时，Python 解释器会在执行输入文件的位置查找它。如果目录不存在，它会搜索 shell 的目录。找到模块后，Python 会读取并执行其内容。当您导入模块时，您的程序将获得对其函数和变量的访问权限。

### 在程序中使用模块

"import" 语句是访问 Python 模块最常用的方式。"import" 语句允许您导入单个模块或多个模块。导入模块时，必须指定模块名称。例如，要导入 math 模块，您可以键入：

```
>>> import math
```

导入后，您可以通过键入 "math." 后跟要使用的函数、类或变量的名称来访问模块的函数、类和变量。例如，如果您只想使用 math 模块中的平方根（sqrt）函数，可以使用以下语句：from math import sqrt 。要使用 "math" 模块中的 "sqrt" 函数，您可以键入：

```
>>> result = math.sqrt(4)
>>> print(result) # 2
```

这将使您只能访问 math 模块中的那一个函数。您还可以使用 "from" 关键字导入模块的所有内容。例如，如果您想导入 math 模块的所有内容，可以使用此语句：from math import *。

总之，Python 导入模块是扩展程序功能的绝佳方式。模块允许您添加对新功能和库的支持，使您的程序更加强大和灵活。如果您不确定使用哪个模块，有许多在线资源可以帮助您找到最适合您需求的模块。

## Python 用户定义函数参考表

用户定义函数是程序员可以重复使用的代码块。它们接受参数，返回值，甚至可以捕获（绑定）局部变量。根据上下文，用户定义函数也称为“用户定义方法”或“用户定义运算符。”

Python 的用户定义函数与其他编程语言中的函数非常相似。它们使您能够创建自己的自定义操作，这些操作可以使用不同的输入多次使用。在处理包含许多重复任务的大型程序时，用户定义函数非常有用。您可以使用用户定义函数将单调的代码分成较小的块，然后在整个程序中重复使用这些块。用户定义函数也称为“方法”。它们基本上是可以从 Python 脚本文件中的任何位置调用的代码块。

| 语句 | 基本含义 | Python 示例表达式 |
| :--- | :--- | :--- |
| `def statement` | 在 Python 中，def 关键字表示函数定义的开始。Python 函数名应采用小写命名约定以提高可读性。多单词函数名使用 snake_case 命名约定以提高可读性。冒号 (:) 表示头语句的结束。可以使用 docstring 来描述函数的功能。然后，如果需要，使用 return 语句。 | >>> def salute(name):
...     """
...     This function salutes
...     the person passed in as
...     parameter
...     """
>>> print("Hello, " + name + ", Good day!") |
| 调用函数 | 定义后，我们可以直接从另一个程序或函数中调用函数。要调用函数，只需输入所需的函数名称及所需参数即可。 | >>> def salute(name):
...     """
...     This function salutes
...     the person passed in as
...     parameter
...     """
>>> print("Hello, " + name + ", Good day!")
>>> salute('Mike')
### OUTPUT
>>> Hello, Mike, Good day! |




## Python 内置函数参考表

内置函数是随 Python 安装一起提供的函数。它们是执行特定操作或任务的简短代码片段，可以直接执行，无需先创建外部函数或过程。许多 Python 内置函数是专门为常见任务设计的，例如字符串操作、列表处理和数学运算。在本速查表中，我们将介绍一些比较重要的 Python 内置函数。

| 运算符（语法） | 基本含义 | Python 中的示例表达式 |
| :--- | :--- | :--- |
| abs() | 返回一个数字的绝对值。 | >>> abs(-1)<br># OUTPUT:<br>1 |
| aiter() | 为异步可迭代对象返回一个异步迭代器。 | >>> async def aiter(iterable):<br>...     async for element in aiter(iterable):<br>...         if element:<br>...             return True<br>...     return False |
| all() | 如果可迭代对象的所有元素都为真，则返回 True。 | >>> all([True, True, True])<br># OUTPUT:<br>True<br>>>> all([True, False, False])<br># OUTPUT:<br>False |
| any() | 如果可迭代对象的任一元素为真，则返回 True。 | >>> any([False, False, False])<br># OUTPUT:<br>False<br>>>> any([0, True, False])<br># OUTPUT:<br>True |
| ascii() | 返回一个字符串，其中包含对象的可打印表示形式。 | >>> ascii('A')<br># OUTPUT:<br>'A' |
| bin() | 将整数转换为二进制字符串。 | >>> bin(100)<br># OUTPUT:<br>'0b1100100' |
| bool() | 返回一个布尔值。 | >>> bool(0)<br># OUTPUT:<br>False<br>>>> bool(1)<br># OUTPUT:<br>True |
| breakpoint() | 打开 Python 调试器的控制台调试器。 | # Old way, debugger needed to be imported<br>>>> import pdb<br>>>> pdb.set_trace()<br># New way, debugger can be called inside script.<br>>>> breakpoint(argument, keywords) |
| bytearray() | 该函数生成一个名为 bytearray 的对象，它是传入字节组成的数组。 | >>> arr_size = 3<br>>>> arr_size2 = 4<br>>>> arr = bytearray(arr_size)<br>>>> arr1 = bytearray(arr_size2)<br>>>> print(arr1)<br># OUTPUT:<br>bytearray(b'\x00\x00\x00')<br>bytearray(b'\x00\x00\x00\x00') |
| bytes() | 该函数返回一个不可变对象，其初始大小和数据与指定的一致。 | >>> arr_size = 3<br>>>> arr_size2 = 4<br>>>> arr1 = bytes(arr_size)<br>>>> arr2 = bytes(arr_size2)<br>>>> print(arr1)<br># OUTPUT:<br>b'\x00\x00\x00\x00'<br>b'\x00\x00\x00\x00\x00' |
| callable() | 作为 callable() 方法唯一参数的对象，如果该对象看起来可调用，则返回 True，否则返回 False。 | >>> class Name:<br>...     def call(self):<br>...         print("Print Something")<br>>>> print(callable(Name))<br># OUTPUT:<br>True # function 'Name' is callable |
| chr() | chr() 方法将整数转换为对应的 Unicode 字符并返回。 | >>> print(chr(99))<br># OUTPUT:<br>c<br>>>> print(chr(55))<br># OUTPUT:<br>7 |
| classmethod() | 将方法转换为类方法。 | >>> class Student:<br>...     score = 0<br>...     def calculate_score(self, obtained_score):<br>...         score = obtained_score<br>...         print('Obtained Final Score:', score)<br>...<br>>>> Student.calculate_score() # class method<br>>>> student1 = Student.calculate_score<br>>>> student1(79)<br># OUTPUT:<br>Obtained Final Score: 79 |
| compile() | 将源代码编译为代码对象或 AST 对象。 | >>> codeString = 'a = 10'<br>>>> bIn85 = b'adda+b\nprint("summation =",add)'<br>>>> codeObj = compile(codeString, 'astring', 'exec')<br>>>> exec(codeObj)<br># OUTPUT:<br>87 |
| complex()<br>complex(real, imag) | 返回一个值为 real + imag*1j 的复数；或者将字符串或数字转换为复数。 | >>> z = complex(2, -8)<br>>>> print(z)<br># OUTPUT:<br>(2-8j) |
| delattr(object, name) | 删除指定名称的属性（前提是对象允许）。 | >>> class values:<br>...     a = 7<br>...     b = 7<br>>>> point = values()<br>>>> print('a = ', point.a) # OUTPUT: 7<br>>>> print('b = ', point.b)<br>>>> delattr(values, 'b') # Deleting attribute b<br>>>> print('a = ', point.a) # OUTPUT: 7<br>>>> print('b = ', point.b) # error message |
| dict()<br>dict(**kwarg)<br>dict(mapping, **kwarg)<br>dict(iterable, **kwarg) | 创建一个新的字典。 | >>> numbers = dict(x=2, y=3)<br>>>> type(numbers) # numbers<br># OUTPUT:<br>numbers = {'x': 2, 'y': 3}<br><class 'dict'> |
| dir()<br>dir(object) | 返回当前局部作用域中的名称列表。 | >>> class Student:<br>...     def __init__(self, name, grade):<br>...         self.name = name<br>...         self.grade = grade<br>>>> student = Student('Jane', 'A')<br>>>> print(dir(student))<br># OUTPUT:<br>['age', 'grade', 'name'] |
| divmod()<br>divmod(number1, number2) | 返回由整数商和余数组成的数字对（商和余数）。 | >>> result = divmod(12, 3)<br>>>> print('Quotient and Remainder = ', result)<br># OUTPUT:<br>Quotient and Remainder = (4, 0) |
| enumerate()<br>enumerate(iterable, start=0) | 返回一个 enumerate 对象。 | >>> languages = ['French', 'English', 'Spanish']<br>>>> enumerateLang = enumerate(languages)<br>>>> print(list(enumerateLang))<br># OUTPUT:<br>[(0, 'French'), (1, 'English'), (2, 'Spanish')] |
| eval()<br>eval(expression, globals=None, locals=None) | 计算表达式并执行它。 | >>> number = 4.5<br>>>> # eval performs the multiplication passed as argument<br>>>> number_square = eval('number * number')<br>>>> print(number_square)<br># OUTPUT:<br>20.25 |
| exec()<br>exec(object, globals, locals) | 该函数支持动态执行 Python 代码。 | >>> multiply = 'a = 8\nb=12\nprint("times ", a*b)'<br>>>> exec(multiply)<br># OUTPUT:<br>times = 96 |
| filter()<br>filter(function, iterable) | 从可迭代对象的元素中构造一个迭代器，这些元素使函数返回 true。 | >>> all_numbers = [11, 12, 13, 14, 15, 16, 17, 18]<br>>>> def check_even(number):<br>...     if number % 2 == 0:<br>...         return True<br>...     return False<br>>>> filter_elements = filter(check_even, all_numbers)<br>>>> EvenNumbers_iterator = filter(check_even, all_numbers)<br>>>> print(list(EvenNumbers_iterator))<br># OUTPUT:<br>[12, 14, 16, 18] |
| float([x])<br>可选（x：数字或字符串） | 返回由数字或字符串 'x' 构造的浮点数。 | >>> division = 75/4<br>>>> # convert int to float<br>>>> float_val = float(division)<br>>>> print(float_val)<br># OUTPUT:<br>18.75 |
| format(value[, format_spec])<br>value：需要格式化的值<br>format_spec：值应如何格式化。 | 将值转换为“格式化”表示形式。 | # Format integer value by adding "$" and ","<br>>>> print(format(1458, "$#,*"))<br># OUTPUT:<br>$1,458 |
| frozenset([iterable]) | 返回一个 frozenset 对象，该对象使用给定可迭代对象中的元素进行初始化。 | # random dictionary<br>>>> random_dic = {"City": "Miami", "Race": "Multi Racial", "Population": 50000}<br>>>> fset = frozenset(demography)<br>>>> print("The frozen set is: ", fset)<br># OUTPUT:<br>The frozen set is: frozenset({'City', 'Race', 'Population'}) |
| getattr(object, name[, default])<br>object：要返回其指定名称属性值的对象。<br>name - 包含属性名称的字符串。<br>default（可选）- 如果未找到指定名称的属性，则返回的值 | 返回对象指定名称属性的值。 | >>> class Human:<br>...     species = 'sapiens'<br>...     def __init__(self, name):<br>...         self.name = name<br>>>> person = Human('genus')<br>>>> genus = getattr(person, 'genus')<br>>>> species = getattr(person, 'species')<br>>>> print(species)<br># OUTPUT:<br>Homo sapiens |
| globals() | 返回实现当前全局表的字典。 | >>> height = 7<br>>>> globals()["height"] = 5<br>>>> print("The height is: ", height)<br># OUTPUT:<br>The height is: 5 |





## 第 10 条 —— 内置函数速查表

| 运算符（语法） | 基本含义 | Python 示例表达式 |
| :--- | :--- | :--- |
| `hasattr(object, name)` | 如果该字符串是对象某个属性的名称，则返回 True。 | >>> brand = "Nike"<br>>>> style = "Low top"<br>>>> shoe = {"brand": brand, "style": style}<br>>>> print("The shoe type has brand:", hasattr(shoe, "brand"))<br>>>> print("The shoe type has color:", hasattr(shoe, "color"))<br><br>OUTPUT:<br>>>> The shoe type has brand: True<br>>>> The shoe type has color: False |
| `hash(object)` | 返回对象的哈希值。 | # hash for integer unchanged<br>>>> print("Hash for 25 is:", hash(25))<br># hash for decimal<br>>>> print("Hash for 3.145 is:", hash(3.145))<br><br># OUTPUT:<br>Hash for 25 is: 25<br>Hash for 3.145 is: 3350898992387958211 |
| `hex(object)` | 将整数转换为小写十六进制字符串。 | >>> value = 85<br>>>> print(value, 'in hex is', hex(value))<br><br># OUTPUT:<br>>>> 85 in hex is 0x55 |
| `id(object)` | 返回对象的唯一标识或“身份”。 | >>> print("value of 3 = ", id(3))<br>>>> a = 3<br>>>> print("value of a =", id(a))<br>>>> print("value of b =", id(b))<br><br># OUTPUT:<br>>>> value of 3 = 9789956<br>>>> value of a = 9789956<br>>>> value of b = 7798966 |
| `import module as name` | 将一个模块中的代码导入到另一个程序中。 | # to import a standard math module<br>>>> import math as m<br>>>> print("What is the value of pi:", m.pi)<br><br># OUTPUT:<br>>>> What is the value of pi: 3.141592653589793 |
| `input()` | 该函数接受一个输入，并将其转换为字符串。 | >>> age = input('Enter your age: ')<br><br># OUTPUT:<br>>>> Enter your age: 18<br>>>> 18 |
| `int(value[, base])` | 将任意 Python 数字或数字值转换为整数 | # int() with an integer value<br>>>> print("int(456) is: ", int(456))<br># int with a floating point value<br>>>> print("int(456.87) is: ", int(456.87))<br># int() with a numeric string value<br>>>> print("int('456') is: ", int('456'))<br># OUTPUT:<br>>>> int(456) is: 456<br>>>> int(456.87) is: 456<br>>>> int('456') is: 456 |
| `isinstance(object, classinfo)` | 如果 object 参数是某个类的实例，则返回 True。 | >>> number = 12.5<br>>>> result = isinstance(number, list)<br>>>> print("number: ", "instance of list?", result)<br>>>> result = isinstance(number, int)<br>>>> print("number: ", "instance of int?", result)<br>>>> result = isinstance(number, float)<br>>>> print("number: ", "instance of float?", result)<br># OUTPUT:<br>>>> number:  instance of list? False<br>>>> number:  instance of int? False<br>>>> number:  instance of float? True |
| `issubclass(class, classinfo)` | 如果 class 参数是 classinfo 的子类，则返回 True（第二个参数可以是 class 参数的元组） | # class Polygon:<br>>>> def shape(self):<br>>>>     ...<br>>>> class Triangle(Polygon):<br>>>>     def shape(self):<br>>>>         ...<br>>>> print("Triangle a polygon?", issubclass(Triangle, Polygon))<br>>>> print("Triangle a list?", issubclass(Triangle, list))<br># OUTPUT:<br>>>> Triangle a polygon? True<br>>>> Triangle a list? False |
| `iter(object[, sentinel])` | 返回一个迭代器对象。 | # List of shoes brands<br>>>> shoes = ["Nike", "Adidas", "Puma"]<br>>>> shoes_iter = iter(shoes)<br>>>> print(next(shoes_iter)) # print first item in list<br>>>> print(next(shoes_iter)) # print second item in list<br>>>> print(next(shoes_iter)) # print third item in list<br># OUTPUT:<br>>>> Nike<br>>>> Adidas<br>>>> Puma |
| `len()` | 返回对象的长度（项目的数量）。 | >>> shoes = ['Nike', 'Adidas', 'Puma']<br># Compute the length of string characters in shoes list<br>>>> length = len(shoes)<br>>>> print("The number of types of shoes: ", length)<br># OUTPUT:<br># The number of types of shoes: 3 |
| `list()` | list 实际上不是一个函数，而是一个类型。list 会复制序列类型。 | >>> name = 'Roberts'<br>>>> name_list = list(name) # convert string to list<br>>>> print(name_list)<br>>>> print(type(name_list)) # check type of text_list<br># OUTPUT:<br># ['R', 'o', 'b', 'e', 'r', 't', 's']<br># <class 'list'> |
| `locals()` | 更新并返回一个字典，该字典表示当前的局部符号表。 | >>> def LocalsName():<br>>>>     name = 'John'<br>>>>     print(name)<br>>>>     locals()[name] = 'Mike';<br>>>>     print(name)<br>>>> LocalsName()<br># OUTPUT:<br># John<br># John |
| `map(function, iterable, ...)` | 返回一个迭代器，将 function 应用于 iterable 的每一项，并产出结果。 | >>> def solve_square(n):<br>>>>     return n ** 2<br>>>> values = [1, 2, 3, 4, 5]<br>>>> result = map(solve_square, values)<br>>>> print(result)<br># converting map object to set<br>>>> result_square = set(result)<br>>>> print(result_square)<br># OUTPUT:<br># <map object at 0x7fd6d8dd090><br># {1, 4, 9, 16, 25} |
| `max(iterable, *[, key, default])`<br>`max(arg1, arg2, *args[, key])` | 返回可迭代对象中最大的项目，或两个及以上参数中最大的那个。 | >>> number_set = {10, 10, 8, 18, 18, 22}<br>>>> print("The largest number value is:", max(number_set))<br>>>> largest_number = max(number_set)<br>>>> print("The largest number value is:", largest_number)<br># OUTPUT:<br># The largest number value is: 22<br># The largest number value is: 22 |
| `min(iterable, *iterables[, key, default])` | 返回可迭代对象中最小的项目。 | >>> number_set = [10, 10, 8, 10, 10, 22]<br>>>> smallest_number = min(number_set);<br>>>> print("The smallest number value is: ", smallest_number)<br># OUTPUT:<br>>>> The smallest number value is: 8 |
| `next(iterator[, default])` | 从迭代器中取出下一个项目。 | >>> sports = ['football', 'basketball', 'baseball',]<br>>>> comp_list = ['cricket', 'baseball']<br>>>> iterator_sports = iter(sports)<br># next returns first element<br>>>> print(next(iterator_sports))<br># print second item in list<br>>>> print(sports[1])<br># next returns second element<br>>>> print(next(iterator_sports))<br># print third item in list<br>>>> print(sports[2])<br># OUTPUT:<br>>>> Football<br>>>> Basketball |
| `object()` | 返回一个没有任何特性的对象。 | >>> run_object = object()<br>>>> print(type(run_object))<br># OUTPUT:<br>>>> <class 'object'> |
| `oct(x)` | 将整数转换为字符串。 | >>> print("octal of decimal oct(8) is :", oct(8))<br>>>> print("octal of binary oct(0b100) is :", oct(0b100))<br>>>> print("octal of hexadecimal oct(0xB) is :", oct(0xB))<br># OUTPUT:<br>>>> octal of decimal oct(8) is: 0o10<br>>>> octal of binary oct(0b100) is: 0o4<br>>>> octal of hexadecimal oct(0xB) is: 0o13 |
| `open(file, mode='r')`<br>'r' = 以读取模式打开文件。<br>'w' = 以写入模式打开文件。<br>'x' = 以独占创建模式打开文件。<br>'a' = 以追加模式打开文件，在文件末尾追加内容而不截断文件。<br>'t' = 以文本模式打开。<br>'b' = 以二进制模式打开。<br>'+' = 以更新模式（读取和写入）打开文件 | 打开文件并返回相应的文件对象。 | # opens the file in reading mode<br>>>> f = open("file_path", mode='r')<br># OUTPUT:<br>>>> Will open the path file. |
| `ord()`<br>`chr(i)` | 返回一个表示某字符 Unicode 码的整数。 | >>> print(ord("9")) # OUTPUT: 57<br>>>> print(ord("M")) # OUTPUT: 72<br>>>> print(ord("?")) # OUTPUT: 37 |
| `pow()`<br>`pow(number, power, modulus [optional])` | 返回 base 的 exp 次幂；若给出 modulus，则返回取模结果。 | >>> print(pow(2, 3)) # returns 2^3<br>>>> print(pow(2, 3, 3)) # returns 2^3 % 3<br>>>> print(pow(2, -3)) # returns 0.125<br>>>> print(pow(2, -3, 3)) # returns 2<br>OUTPUT:<br>>>> 8<br>>>> 2<br>>>> 0.125<br>>>> 2 |
| `print()` | 将对象输出到文本流文件。 | >>> statement = "Python is easy to learn"<br>>>> print(statement)<br>OUTPUT:<br>>>> Python is easy to learn |
| `property(fget=None, fset=None, fdel=None, doc=None)` [doc-string] | 返回一个 property 属性。<br>`fget (optional)` - 用于获取属性值的函数。默认为 None。<br>`fset (optional)` - 用于设置属性值的函数。默认为 None。<br>`fdel (optional)` - 用于删除属性值的函数。默认为 None。<br>`doc (optional)` - 一个包含该属性文档（docstring）的字符串。 | >>> class Food:<br>>>>     def __init__(self, food):<br>>>>         self.food = food<br>>>>     def get_food(self):<br>>>>         return self.food<br>>>>     def set_food(self, food):<br>>>>         self.food = food<br>>>>     def del_food(self):<br>>>>         del self.food<br>>>>     food = property(get_food, set_food, del_food, 'doc string for food')<br># Set property to use get_food, set_food, and del_food methods<br>>>> p = Food('pizza')<br>>>> p.food = 'burger'<br>>>> del p.food<br># OUTPUT:<br>>>> Getting food<br>>>> Setting name to burger<br>>>> Deleting food |




| 操作符（语法） | 基本含义 | Python 中的示例表达式 |
| :--- | :--- | :--- |
| repr()<br>repr(obj) | 返回一个包含对象可打印表示形式的字符串。 | >>> name = "John"<br>>> print(repr(name))<br># OUTPUT:<br>'John' |
| reversed()<br>reversed(sequence_object)<br>sequence_object - 一个可迭代对象（tuple、string、list、range 等） | 返回一个反向迭代器。 | >>> seq_name = 'Michael'<br># reverse of a name<br>>> print(list(reversed(seq_name)))<br>>> seq_name == range(5, 9)<br>>> seq_range = range(9, 5, -1)<br>>> print(list(reversed(seq_range)))<br># OUTPUT:<br>['e', 'l', 'a', 'c', 'i', 'h', 'M']<br>['k', '7', '6', '5'] |
| round()<br>round(number[, ndigits])<br>number - 要舍入的数字 | 返回数字四舍五入到小数点后 ndigits 位精度。<br>如果省略 ndigits 或为 None，函数默认为 0。 | >>> number = 19.28<br>>> rounded_number = round(number)<br># round(19.28) to the nearest integer<br># print(rounded_number)<br># OUTPUT:<br>19 |
| set()<br>set(iterable) | 返回一个新的 set 对象。 | >>> print(set('Python'))<br># OUTPUT:<br>{'e', 'r', 'w', 'y', 't', 'o', 'p'} |
| slice()<br>slice(stop)<br>slice(start, stop[, step])<br>start (optional) - 对象切片开始的起始整数。如果未提供，默认为 None。<br>stop - 对象切片结束的整数。<br>step (optional) - 决定每个索引之间切片增量的整数值。如果未提供，默认为 None。 | 返回一个表示一组索引的切片对象。 | >>> text = 'Michael_Jackson'<br># get slice object to slice Michael<br>>> sliced_text = slice(7)<br>>> print(text[sliced_text])<br># OUTPUT:<br>Michael |
| sorted()<br>sorted(iterable, key=None, reverse=False) | 从 iterable 的项目中返回一个新的已排序列表。 | >>> values = [4, 2, 12, 5, 7, 1]<br>>> sorted_values = sorted(values)<br>>> print(sorted_values)<br># OUTPUT:<br>[1, 2, 4, 5, 7, 12] |
| reversed() | 返回一个按逆序访问给定序列的迭代器。 | |
| key (可选) - 用作排序比较键的函数。默认为 None。 | | |
| staticmethod()<br>staticmethod(function) | 将方法转换为静态方法。 | >>> class Multiply:<br>>> def multiplyNumbers(x, y):<br>>> return x * y<br>>> Multiply.multiplyNumbers = staticmethod(Multiply.multiplyNumbers)<br>>> print( |
| super() | 返回一个代理对象，允许你访问基类的方法。 | >>> class animal(object):<br>>> def __init__(self, animalName):<br>>> print(animalName, 'is a domesticated animal.')<br>>> class horse(animal):<br>>> def __init__(self):<br>>> print('horse has strong legs.')<br>>> super().__init__('horse')<br><br># OUTPUT:<br>horse has strong legs.<br>horse is a domesticated animal. |
| tuple() | 与其说是一个函数，不如说是一个序列类型 | >>> creating tuple from a list<br>>> tup1 = tuple([5, 4, 3])<br>>> print(tup1, tup2)<br><br># creating a tuple from a string<br>>> tup1 = tuple('Michael')<br>>> print(tup1, tup2) |
| type() | 返回对象的类型。 | >>> alpha_list = ['a', 'b', 'c']<br>>> type(alpha_list)<br>>> alphanumeric_dict = {'A': 'one', 'B': 'two'}<br>>> type(alphanumeric_dict)<br># OUTPUT:<br><class 'list'><br><class 'dict'> |
| vars() | | >>> class players:<br>>> def __init__(self, Jordan=1, Kareem=2):<br>>> self.Jordan = Jordan<br>>> self.Kareem = Kareem<br>>> NBAplayers = players()<br>>> # returns __dict__ of the NBAplayers object<br>>> print(vars(NBAplayers))<br># OUTPUT:<br>{'Jordan': 1, 'Kareem': 2} |
| object() | 返回给定对象的 ... 对象实例，或 ... 属性。 | |
| zip() | 接受可迭代对象（可以是零个或多个），将它们聚合为元组并返回。 | >>> people = ['John', 'Lisa', 'Mark']<br>>> heights = [4.5, 3.8, 5.6]<br>>> result = zip(people, heights)<br>>> print(result)<br>>> print(list(result))<br># OUTPUT:<br>[('John', 4.5), ('Lisa', 3.8), ('Mark', 5.6)] |
