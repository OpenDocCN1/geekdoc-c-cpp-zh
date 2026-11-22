

## 使用时区

最后，有几个函数可用于帮助您的 Date 对象使用本地时间值和时区：

- The getTimezoneOffset() function gives you the local time zone's offset from UTC (Coordinated Universal Time, based on the old Greenwich Mean Time standard). In this case, local refers to the location of the browser. (Of course, this works only if the user has set his or her system clock accurately.)
- getTimezoneOffset() 函数可为您提供本地时区相对于 UTC（协调世界时，基于旧格林威治标准时间）的偏移量。在此，local 是指浏览器的位置。（当然，这仅在用户准确设置了系统时钟时才有效。）

- The toUTCString() function converts the date object's time value to text, using UTC.
- toUTCString() 函数使用 UTC 将日期对象的时间值转换为文本。

- The toLocaleString() function converts the date object's time value to text, using local time.
- toLocaleString() 函数使用本地时间将日期对象的时间值转换为文本。

Along with these basic functions, JavaScript includes UTC versions of several of the functions described previously. These are identical to the regular commands, but they work with UTC instead of local time:
除了这些基本函数外，JavaScript 还包含前面描述的几个函数的 UTC 版本。这些函数与常规命令相同，但使用 UTC 而不是本地时间：

- The getUTCDate() function gets the day of the month in UTC time.
- getUTCDate() 函数获取 UTC 时间中的月份日期。
- The getUTCDay() function gets the day of the week in UTC time.
- getUTCDay() 函数获取 UTC 时间中的星期几。
- The getUTCFullYear() function gets the four-digit year in UTC time.
- getUTCFullYear() 函数获取 UTC 时间中的四位年份。
- The getUTCMonth() function returns the month of the year in UTC time.
- getUTCMonth() 函数返回 UTC 时间中的年份月份。
- The getUTCHours(), getUTCMinutes(), getUTCSeconds(), and getUTCMilliseconds() functions return the components of the time in UTC.
- getUTCHours()、getUTCMinutes()、getUTCSeconds() 和 getUTCMilliseconds() 函数返回 UTC 时间的组件。
- The setUTCDate(), setUTCFullYear(), setUTCMonth(), setUTCHours(), setUTCMinutes(), setUTCSeconds(), and setUTCMilliseconds() functions set the time in UTC.
- setUTCDate()、setUTCFullYear()、setUTCMonth()、setUTCHours()、setUTCMinutes()、setUTCSeconds() 和 setUTCMilliseconds() 函数设置 UTC 时间。

## 转换日期格式

Two special methods of the Date object enable you to convert between date formats. Instead of using these methods with a Date object you created, you use them with the built-in object Date itself. These include the following:
Date 对象的两个特殊方法可让您在日期格式之间进行转换。不要将这些方法与您创建的 Date 对象一起使用，而是与内置对象 Date 本身一起使用。这些方法包括：

- The Date.parse() method converts a date string, such as April 8, 2017, to a Date object (number of milliseconds since 1/1/1970).
- Date.parse() 方法将日期字符串（例如 2017年4月8日）转换为 Date 对象（自 1/1/1970 以来的毫秒数）。
- The Date.UTC() method does the opposite. It converts a Date object value (number of milliseconds) to a UTC (GMT) time.
- Date.UTC() 方法则相反。它将 Date 对象值（毫秒数）转换为 UTC（GMT）时间。

## if 语句

No matter if you're using functions, built-in objects, or objects of your own creation, one of the most important features of any computer language is the capability to flow through a series of statements that might change based on the values of variables or input from the user. An example of flow control is the use of the if statement.
无论您使用的是函数、内置对象还是自行创建的对象，任何计算机语言最重要的特性之一就是能够根据变量值或用户输入而可能发生变化的一系列语句进行流程控制。if 语句的使用就是流程控制的一个示例。

The if statement is the main conditional statement in JavaScript. This statement means much the same in JavaScript as it does in English—for example, here is a typical conditional statement in English:
if 语句是 JavaScript 中的主要条件语句。该语句在 JavaScript 中的含义与在英语中大致相同——例如，下面是英语中的一个典型条件语句：

If the phone rings, answer it.
如果电话响起，请接听。

This statement consists of two parts: a condition (If the phone rings) and an action (answer it). The if statement in JavaScript works much the same way. Here is an example of a basic if statement:
该语句包含两部分：条件（If the phone rings）和动作（answer it）。JavaScript 中的 if 语句的工作方式大致相同。下面是一个基本 if 语句的示例：

```
if (a == 1) alert("I found a 1");
```

This statement includes a condition (if a equals 1) and an action (display a message). This statement checks the variable a and, if it has a value of 1, displays an alert message. Otherwise, it does nothing.
该语句包含一个条件（if a equals 1）和一个动作（display a message）。该语句检查变量 a，如果其值为 1，则显示警告消息。否则，不执行任何操作。

If you use an if statement like the preceding example (that is, all on one line), you can use only a single statement as the action. However, you can also use multiple statements for the action by enclosing the entire if statement in curly braces ({}), as shown here:
如果您使用类似于前面示例的 if 语句（即全部写在一行上），则只能使用单个语句作为动作。但是，您也可以通过将整个 if 语句括在花括号（{}）中，为动作使用多个语句，如下所示：

```
if (a == 1) {
  alert("I found a 1");
  a = 0;
}
```

This block of statements checks the variable a once again. If the value of the variable matches 1, it displays a message and sets a back to 0.
这段语句块再次检查变量 a。如果变量的值匹配 1，则显示一条消息并将 a 重新设置为 0。

It's up to you, as a matter of personal style, whether you use the curly braces for single statements within flow control structures. Some people (such as me) find it easier to read if all the flow control structures are clearly delineated through the use of curly braces no matter their length, and other developers are perfectly happy using a mix of single-line conditional statements and statements within braces. It doesn't really matter which you use; just try to use them consistently for easier ongoing maintenance, and follow any practices dictated by your team or project.
在流程控制结构中，是否为单个语句使用花括号，取决于您的个人风格。有些人（比如我）发现，无论长短，如果所有流程控制结构都通过使用花括号清晰划分，则更易于阅读；而其他开发人员则很乐意混合使用单行条件语句和花括号内的语句。您使用哪种方式并不重要；只需尽量保持一致，以便于后续维护，并遵循团队或项目规定的任何做法。

### 条件运算符

The action part of an if statement can include any JavaScript statement, but the condition part of the statement uses its own syntax. This is called a conditional expression.
if 语句的动作部分可以包含任何 JavaScript 语句，但语句的条件部分使用其自身语法。这称为条件表达式。

A conditional expression usually includes two values to be compared (in the preceding example, the values were a and 1). These values can be variables, constants, or even expressions in themselves.
条件表达式通常包括两个要比较的值（在前面的示例中，这些值为 a 和 1）。这些值可以是变量、常量，甚至本身就是表达式。

> **注意**
> Either side of the conditional expression can be a variable, a constant, or an expression. You can compare a variable and a value, or two variables. (You can also compare two constants, but there's usually no reason to.)
> **注意**
> 条件表达式的任一侧都可以是变量、常量或表达式。您可以比较变量和值，或两个变量。（您也可以比较两个常量，但通常没有必要。）

Between the two values to be compared is a conditional operator. This operator tells JavaScript how to compare the two values. For instance, the == operator that you saw in the preceding section is used to test whether the two values are equal.
在两个要比较的值之间是条件运算符。该运算符告诉 JavaScript 如何比较这两个值。例如，您在前面部分看到的 == 运算符用于测试两个值是否相等。

Various conditional operators are available:
可用的各种条件运算符如下：

- ==—Is equal to
- ==—等于
- !=—Is not equal to
- !=—不等于
- <—Is less than
- <—小于
- >—Is greater than
- >—大于
- >=—Is greater than or equal to
- >=—大于或等于
- <=—Is less than or equal to
- <=—小于或等于
- ===—Is equal to, both in value and type
- ===—相等，包括值和类型

> **注意**
> Be sure not to confuse the equality operator (==) with the assignment operator (=), even though they both might be read or referred to as “equals.” Remember to use = when assigning a value to a variable, and use == when comparing values. Confusing these two is one of the most common mistakes in programming (JavaScript or otherwise).
> **注意**
> 请务必不要将相等运算符（==）与赋值运算符（=）混淆，尽管两者都可能被读作或称为“等于”。请记住，为变量赋值时使用 =，比较值时使用 ==。混淆这两者是编程（无论是 JavaScript 还是其他语言）中最常见的错误之一。

### 使用逻辑运算符组合条件

Often, you'll want to check a variable for more than one possible value, or check more than one variable at once. JavaScript includes logical operators, also known as Boolean operators, for this purpose. For example, the following two statements check different conditions and use the same action:
通常，您可能希望检查变量是否有多个可能的值，或一次检查多个变量。JavaScript 包含逻辑运算符（也称为布尔运算符）用于此目的。例如，下面两条语句检查不同的条件并使用相同的动作：

```
if (phone == "") alert("error!");
if (email == "") alert("error!");
```

Using a logical operator, you can combine them into a single statement:
使用逻辑运算符，您可以将它们合并为单条语句：

```
if ((phone == "") || (email == "")) alert("Something Is Missing");
```

This statement uses the logical Or operator (||) to combine the conditions. Translated into English, this would be, “If the phone number is blank or the email address is blank, display an error message.”
该语句使用逻辑 Or 运算符（||）来组合条件。翻译成英语，即“如果电话号码为空或电子邮件地址为空，则显示错误消息。”

An additional logical operator is the And operator, &&. Consider this statement:
另一个逻辑运算符是 And 运算符 &&。请考虑以下语句：

```
if ((phone == "") && (email == "")) alert("Both Values Are Missing");
```

In this case, the error message will be displayed only if both the email address and phone number variables are blank.
在这种情况下，只有当电子邮件地址和电话号码变量都为空时，才会显示错误消息。

> **提示**
> If the JavaScript interpreter discovers the answer to a conditional expression before reaching the end, it does not evaluate the rest of the condition. For example, if the first of two conditions separated by the || operator is true, the second is not evaluated because the condition (one or the other has already been met). You can take advantage of operators to improve the speed of your scripts.
> **提示**
> 如果 JavaScript 解释器在到达末尾之前就发现了条件表达式的答案，则不会对条件的其余部分进行求值。例如，如果由 || 运算符分隔的两个条件中的第一个为真，则不会对第二个进行求值，因为条件（其中之一已满足）。您可以利用运算符来提高脚本的速度。

A third logical operator is the exclamation mark (!), which means Not. It can be used to invert an expression—in other words, a true expression would become false, and a false one would become true. For example, here’s a statement that uses the Not operator:
第三个逻辑运算符是感叹号 (!)，表示 Not。它可用于反转表达式——换句话说，真表达式将变为假，假表达式将变为真。例如，下面是使用 Not 运算符的语句：

```
if (!phone == "") alert("phone is OK");
```

In this statement, the ! (Not) operator inverts the condition, so the action of the if statement is executed only if the phone number variable is not blank. You could also use the != (Not equal) operator to simplify this statement:
在此语句中，! (Not) 运算符反转了条件，因此只有当电话号码变量不为空时，才会执行 if 语句的动作。您也可以使用 != (Not equal) 运算符来简化此语句：

```
if (phone != "") alert("phone is OK");
```

Both of the preceding statements will alert you if the phone variable has a value assigned to it (it is not blank, or null).
如果 phone 变量已赋值（不为空或 null），上述两条语句都会向您发出警报。

> **提示**
> Logical operators are powerful, but it’s easy to accidentally create an impossible condition with them. For example, the condition (a < 10) && (a > 20) might look correct at first glance. However, if you read it out loud, you get “If a is less than 10 and a is greater than 20”—an impossibility in our universe. In this case, or (||) should have been used to make a meaningful condition.
> **提示**
> 逻辑运算功能强大，但很容易意外创建不可能的条件。例如，条件 (a < 10) && (a > 20) 乍一看可能正确。但是，如果您大声读出来，就会得到“如果 a 小于 10 且 a 大于 20”——在我们的宇宙中这是不可能的。在这种情况下，应该使用 or (||) 来创建有意义的条件。

