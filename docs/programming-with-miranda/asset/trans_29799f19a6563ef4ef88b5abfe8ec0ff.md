

## 2.5.1 替代模式

### 模式匹配模板

在函数中实现模式匹配的通用模板是：

```
function_name pattern_1 = function_body_1
function_name pattern_2 = function_body_2
.
.
.
function_name pattern_N = function_body_N
```

当函数应用于一个参数时，Miranda 会按顺序扫描定义，从最顶层的定义开始，直到实际参数与某个模式匹配。然后求值相关的函数体。在最简单的情况下，函数只有一个模式。由于形式参数是模式的一个实例，迄今为止介绍的所有函数定义也都是这种形式的示例。

以下是函数 not（等同于内置函数 ~，即反转其参数的真值）的实现，演示了模式匹配的简单用法：

```
not True = False
not False = True
```

同样：

```
solomonGrundy "Monday" = "Born"
solomonGrundy "Sunday" = "Buried"
solomonGrundy anyday = "Did something else"
```

在此示例中，anyday 模式将匹配任何其他输入，因此将充当默认情况。请注意，此默认情况必须是最底层的定义（参见第 2.5.2 节）。

### 练习 2.4

修改函数 solomonGrundy，使得星期四和星期五可以被赋予特殊意义。

## 2.5.2 合法模式

模式可以由常量（例如，整数但不是小数，或布尔值 True 和 False）、元组和形式参数名组成。

包含算术、关系或逻辑表达式的模式通常不允许；以下两种情况均错误：

```
wrong (x + y) = "silly"
also_wrong ("a" ++ astring) = "starts with a"
```

但是，采用 (n + k) 形式的模式是合法的，其中 n 将求值为非负整数值，k 是非负整数常量。因此，以下模式对于所有大于零的 n 的实际值都是合法的：

```
decrement (n + 1) = n
```

不幸的是，此功能 *不* 扩展到其他运算符，也不扩展到 n 和 k 为负数或小数的值。

### 重复

与其他具有模式匹配功能的语言不同，Miranda 允许常量和形式参数都被复制：

```
both_equal (x,x) = True
both_equal (x,y) = False

both_zero (0,0) = True
both_zero (x,y) = False
```

模式中重复标识符的出现指示 Miranda 执行相等性检查。因此，在上述示例中，both_equal 只有在其两元组参数的第一个和第二个组件相同（彼此相等）时才会返回 True，而 both_zero 只有在两个组件都等于 0 时才会返回 True。

相等性检查 *仅* 在标识符在单个模式中重复时执行：标识符在多个模式中“垂直”重复是常见的，没有特殊含义。因此，在以下示例中，标识符 x 的多次出现 *不* 会导致执行相等性检查：

```
step_up (0,x) = x
step_up (1,x) = x+1

plus (0,x) = x
plus (x,0) = x
plus (x,y) = x+y

twenty_four_hour (x,"a.m.") = x
twenty_four_hour (x,"p.m.") = x + 12

equals_ten (x, 10) = True
equals_ten (x, y) = False
```

请注意，这不能用于比较函数是否相等：

```
Miranda both_equal (sqrt, sqrt)
program error: attempt to compare functions
```

### 非穷尽模式

在 not 函数中（如第 2.5.1 节所示），布尔类型的两个可能值都已检查。如果程序员没有考虑所有可能的输入选项，Miranda 仍然会允许脚本文件，但可能会生成运行时错误。

```
not False = True
```

```
Miranda not False
True
```

```
Miranda not True
program error: missing case in definition of not
```

尽管程序员可能会忽略他们认为永远不会出现的模式，但通常明智的做法是使用适当的“默认”模式来捕获意外情况。例如，如果 solomonGrundy 函数中将一周的所有天都作为模式处理，那么仍然可能希望有一个最终模式来处理任何不代表一周中某天的字符串。5 参见第 2.9 节，了解 Miranda 错误函数如何处理此模式。

### 求值顺序

必须强调，Miranda 会从顶层模式到底层模式依次检查每个替代项，在第一个成功匹配时停止求值。如果模式是互斥的，那么定义顺序无关紧要。但是，模式可能会重叠，此时定义顺序 *至关重要*，如下面的脚本文件所示：

```
wrong_or x = True
wrong_or (False,False) = False
```

退出编辑器时，Miranda 将报告：

> 语法错误：“wrong_or”定义中不可达的情况
> 在文件 "script.m" 的第 2 行附近发现错误
> 编译中止

强烈建议尽可能使模式互斥。但是，为具有重叠替代模式的函数设计的准则是安排模式，使更具体的情况先出现。在上述示例中，(False,False) 比 x 更不通用，应该是第一个被匹配的模式。

### 函数参数的惰性求值

最后，关于函数参数“惰性求值”的一点注意事项，如第 2.1 节所讨论。Miranda 使用“按需调用”风格的参数求值，因此在以下程序中避免了除以零错误：

```
myfst (x,y) = x
result = myfst (34, (23 / 0))
```

Miranda 结果
34

但是，如果 myfst 使用带有常量的模式匹配，那么除以零错误 *不* 会被避免：

```
myfst (x,0) = x
myfst (x,y) = x
result = myfst (34, (23 / 0))
```

Miranda 结果

```
program error: attempt to divide by zero
```

错误发生是因为对元组第二个组件的模式匹配（以查看它是否等于零）迫使 Miranda 求值除法，以便它可以决定使用第一个函数体还是第二个函数体。

## 2.5.3 守卫

本节演示了如何通过使用关键字 if 和 otherwise 使模式匹配更具选择性和强大功能。

### if

在第 2.1.1 节的 toupper 示例中，没有检查要转换的字符是否在预期范围内。在以下示例中，使用 Miranda 的“守卫”机制演示了如何约束模式：

```
safe_toupper c
  = decode ((code c) - (code 'a') + (code 'A')),
    if (c >= 'a') & (c <= 'z')
safe_toupper c = c
```

这里，只有在守卫条件（紧随逗号标记 (,) 和关键字 if 之后）求值为 True 时，才会执行第一个操作。通常，守卫可以是任何求值为布尔结果的表达式，并且允许存在多个守卫。例如：

```
whichtsign n = "Positive", if n > 0
  = "Zero", if n = 0
  = "Negative", if n < 0
```

### otherwise

关键字 otherwise 的使用展示了捕获默认情况的另一种方式。与其关联的操作只有在模式不满足任何守卫时才会执行。函数 safe_toupper 可以这样写：

```
safe_toupper c
 = decode ((code c) - (code 'a') + (code 'A')),
 if (c >= 'a') & (c <= 'z')
 = c, otherwise
```

请注意，此关键字只能作为任何给定模式的最后一个函数体的默认情况出现。

### 替代模式和守卫模式

替代模式和守卫模式的组合没有限制。例如：

```
check_equiv (0,x) = "Equivalent", if x="Zero"
 = "Not equivalent", otherwise
check_equiv (1,x) = "Equivalent", if x="One"
 = "Not equivalent", otherwise
check_equiv (n,x) = "Out of range of this check"
```

## 2.6 类型信息

本节展示了如何帮助 Miranda 区分形式参数的类型，并介绍了一种与 Miranda 类型系统交互的机制。

### 2.6.1 类型声明

对于迄今为止定义的所有函数，Miranda 系统都能够从其上下文中推断函数参数的类型。但是，情况并非总是如此。例如，关键字 show 是重载的，在退出编辑器时，Miranda 并不总能确定在函数体中使用 show 的函数的隐式类型。因此，如果给定包含以下尝试定义的脚本文件，Miranda 将引发类型错误：

```
wrong_echo x = (show x) ++ (show x)
```

解决方案是使用类型指示符 ::，它不仅在与 Miranda 命令解释器一起使用时报告函数或值标识符的类型，还可以在脚本文件内声明函数或标识符的预期类型。其使用的通用模板是：

```
function_name :: parameter_type -> target_type
```

