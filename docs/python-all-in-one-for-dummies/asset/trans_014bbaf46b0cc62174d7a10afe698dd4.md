
缩进四个空格，但这并非铁律。你只需记住每一行的缩进量必须一致即可。此外，即使只有一行代码需要在条件为真时执行，也可以使用这种缩进语法。事实上，这是在 Python 中编写 if 语句最常见的方式，因为大多数人都认为这从人类可读性的角度来看能让代码更易读。所以，语法实际上是

```
if condition:
    do this
    ...
do this no matter what
```

因此，如果条件为真，则会执行“do this”行，以及任何与其缩进相同的其他行。if 下方的第一个未缩进行无论如何都会执行。因此，你可以像这样编写简单的太阳示例：

```
sun = "down"
if sun == "down":
    print("Good night!")
print("I am here")
```

如图 2-3 所示，这段代码的作用与将代码写在一行上相同。如果 sun 是 "down"，则在执行第二个 print 之前会先打印 "Good night!"。如果 sun 不等于 "down"，则会跳过打印 "Good night!" 的语句。

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_131_0.png)

如果你在纠结在 if 语句中使用单行还是多行更好，这取决于你所说的“更好”是指什么。如果你是指执行速度方面的更好，答案是两者都不是。执行代码时你无法看出速度差异。如果你所说的更好是指对人类程序员来说更易读，大多数人会更偏好第二种方法，即在 if 语句下缩进代码。

请记住，你可以在 if 下缩进任意数量的行，这些缩进的行仅在条件为真时执行。如果条件为假，则不会执行任何缩进的行。缩进行下方的未缩进代码始终会执行，因为它不依赖于条件。下面是一个示例，其中四行代码仅在条件为真时执行：

```
total = 100
sales_tax_rate = 0.065
taxable = True
if taxable:
    print("Subtotal : ${total:.2f}")
    sales_tax = total * sales_tax_rate
    print("Sales Tax : ${sales_tax:.2f}")
    total = total + sales_tax
print("Total : ${total:.2f}")
```

True 和 False 必须首字母大写，其余字母小写。如果以其他方式输入，Python 将无法将其识别为布尔值 True 或 False，代码也不会按预期运行。

注意，在 if 语句中，我们使用了

```
if taxable:
```

这段代码完全没问题，因为我们将 taxable 设为了一个只能是 True 或 False 的布尔值。你可能会看到其他人这样写：

```
if taxable == True:
```

这一行也没问题，对代码没有任何负面影响。== True 只是多余的，因为 taxable 本身已经是 True 或 False 之一了。

无论如何，如你所见，我们先定义了一个 total 变量、一个 sales_tax_rate 变量和一个 taxable 变量。当 taxable 为 True 时，if 下方的四行代码都会执行，最终输出如图 2-4 所示。

当 taxable 设为 False 时，所有缩进的行都会被跳过，显示的 total 是未加销售税的原始总额，如图 2-5 所示。

图 2-4 和 2-5 中的花括号和 .2f 相关内容只是用于格式化，如第 2 册第 1 章中所述，与代码的 if 逻辑无关。

```
total = 100
sales_tax_rate = 0.065
taxable = True
if taxable:
    print("Subtotal : ${total:.2f}")
    sales_tax = total * sales_tax_rate
    print("Sales Tax : ${sales_tax:.2f}")
    total = total + sales_tax
print("Total : ${total:.2f}")
Subtotal : $100.00
Sales Tax : $6.50
Total : $106.50
```

图 2-4：当 taxable 为 True 时，sales_tax 会被加到 total 中。

```
total = 100
sales_tax_rate = 0.065
taxable = False
if taxable:
    print("Subtotal : ${total:.2f}")
    sales_tax = total * sales_tax_rate
    print("Sales Tax : ${sales_tax:.2f}")
    total = total + sales_tax
print("Total : ${total:.2f}")
Total : $100.00
```

图 2-5：当 taxable 为 False 时，sales_tax 不会被加到 total 中。

## 向你的 if 逻辑中添加 else

迄今为止，你已经看过一些代码示例，其中如果某个条件为真，则会执行一些代码。如果条件为假，则会忽略该代码。有时，你可能希望在条件为真时执行一段代码；否则（else），如果条件不为真，则希望执行另一段代码。在这种情况下，你可以在 if 中添加 else:。任何缩进在 else: 下方的代码行仅在条件不为真时执行。逻辑和语法如下：

```
if condition:
    do indented lines here
    ...
else:
    do indented lines here
    ...
do remaining un-indented lines no matter what
```

图 2-6 展示了一个简单的示例，我们使用 datetime.now() 从计算机时钟获取当前时间。如果该时间的小时数小于 12，程序会显示 "Good morning"。否则，它会显示 "Good afternoon"。无论几点钟，它都会打印 "I hope you are doing well!"。因此，如果你编写这样的程序并在早上运行，你会得到相应的问候语，后面跟着 "I hope you are doing well!"，如图 2-6 所示。

```
import datetime as dt
# Get the date and time
now = dt.datetime.now()
# Make a decision based on hour
if now.hour < 12:
    print("Good morning")
else:
    print("Good afternoon")
print("I hope you are doing well!")

Good morning
I hope you are doing well!
```

图 2-6：根据一天中的时间打印初始问候语。

现在你可能会说：“哇，这很了不起。但如果晚上 11 点呢？你真的想说“Good afternoon”吗？我们需要的是一个……else，允许有多个 else 语句。接下来介绍的 elif 语句就派上用场了。”

## 使用 elif 处理多个 else 语句

当 if ... else 不足以处理所有可能性时，就有 elif（如你所料，这是由 else if 组合而成的词）。一个 if 语句可以包含任意数量的 elif 条件。你可以包含也可以不包含一个最终的 else 语句，该语句仅在 if 和所有之前的 elif 都为假时执行。

在最简单的形式中，没有 else 语句的 if 与 elif 的语法是

```
if condition:
    do these indented lines of code
    ...
elif condition:
    do these indented lines of code
    ...
do these un-indented lines of code no matter what
```

鉴于这种结构，有可能没有任何缩进的代码会执行。请看这个示例：

```
light_color = "green"
if light_color == "green":
    print("Go")
elif light_color == "red":
    print("Stop")
print("This code executes no matter what")
```

执行该代码会产生以下结果：

```
Go
This code executes no matter what
```

如果你将灯光颜色改为红色，如下所示：

```
light_color = "red"
if light_color == "green":
    print("Go")
elif light_color == "red":
    print("Stop")
print("This code executes no matter what")
```

结果是

```
Stop
This code executes no matter what
```

假设你将灯光颜色改为红色或绿色以外的任何颜色，如下所示：

```
light_color = "yellow"
if light_color == "green":
    print("Go")
elif light_color == "red":
    print("Stop")
print("This code executes no matter what")
```

执行这段代码会产生以下输出，因为 color == "green" 和 color == "red" 都不为真，因此没有任何缩进代码被执行：

```
This code executes no matter what
```

你可以添加一个 else 选项，它仅在之前的所有条件都为假时发生：

```
light_color = "yellow"
if light_color == "green":
    print("Go")
elif light_color == "red":
    print("Stop")
else:
    print("Proceed with caution")
print("This code executes no matter what")
```

输出是

```
Proceed with caution
This code executes no matter what
```

light_color 是 yellow 这一事实证明只有前两个 if 条件未为真，因此只执行了 else 代码。对于你放入 light_color 变量的任何值也是如此，除了 "red" 或 "green"，因为 else 并不是在寻找特定条件。它只是在逻辑中扮演“如果其他都失败，就执行此操作”的角色。

下面是另一个代码示例，我们将一个名为 age 的变量设为 31。然后我们使用 if ... elif ... else 来决定显示什么：

```
age = 31
if age < 21:
    beverage = "milk"
elif age >= 21 and age < 80:
    beverage = "beer"
else:
    beverage = "prune juice"
print("Have a " + beverage)
```

注释始终是可选的。但向代码添加注释可以使其更易于理解，以便日后参考：

```
age = 31
if age < 21:
    # If under 21, no alcohol
    beverage = "milk"
elif age > 21 and age < 80:
    # Ages 21 - 79, suggest beer
    beverage = "beer"
else:
    # If 80 or older, prune juice might be a good choice.
    beverage = "prune juice"
print("Have a " + beverage)
```

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_136_0.png)

如果你忘记了 if ... elif ... else 的所有语法规则，可以直接让 Copilot、ChatGPT、Claude.ai 或其他生成式 AI 为你编写一个 python if elif else 语句。你应该会得到一些带有正确语法的通用代码，以便入门。
