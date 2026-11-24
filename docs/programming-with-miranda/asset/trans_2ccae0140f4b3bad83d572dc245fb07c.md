

## 7.1 简单抽象类型定义与用法

在 **abstype** 主体中声明的函数为新类型提供公共接口；也就是说，此类型的值只能通过公共接口函数进行操作。

请注意，**abstype** 本身仅指定新类型的 _名称_ 和接口函数的 _类型_——类型和接口函数的定义紧随其后给出，就像它们未被封装为 **abstype** 时一样。这强制执行了这样的意图：类型信息（在签名中）应与实现信息（在随后的函数定义中）分开。

以下示例展示了如何将自然数（即非负整数）视为一个 **abstype** 包，该包由数值类型及其常用关联函数组成。此包通常用于处理负数表示无意义的任何事物，“价格”和“数量”是两个常见案例。

应当注意，包中的函数数量有限，旨在模仿内置算术和关系运算符提供的函数；与内置类型一样，无需为涉及自然数的每一种可能的用户指定操作提供函数。3 提供的函数通常被称为 _原语_，因为它们可以被视为类型的基本构建块。

3 请参见第 7.4 节，了解应打包哪些函数的指导原则。

### 抽象类型定义

```
|| abstype nat specification

abstype nat
with
makeNat :: num -> nat
natEqual :: nat -> nat -> bool
natLess :: nat -> nat -> bool
|| similarly for the other comparison operators

natMinus :: nat -> nat -> nat
natPlus :: nat -> nat -> nat
|| similarly for the other arithmetic operators

natDisplay :: nat -> num
```

```
|| abstype nat implementation details
nat == num
makeNat x
= error "makeNat: non-negative integer expected",
if (x < 0) \/ (~(integer x))
= x, otherwise
natDisplay x = x
natEqual = (=)
natLess = (<)
natMinus x y
= error "natMinus: negative result", if (x - y) < 0
= x - y, otherwise
natPlus = (+)
|| and similarly for the other operators
```

上述代码说明了以下几点：

- 1. 单独的 abstype 毫无用处——程序员还必须为类型和接口函数提供底层定义。

- 2. 签名中声明的每个函数名都必须有对应的定义。如果缺少定义，将出现错误：

```
abstype stack *
with
emptystack :: stack *
pop :: stack * -> *
push :: stack * -> * -> stack *
stack * == [*]
emptystack = []
pop [] = error "empty stack"
pop (x : xs) = x
```

```
compiling script.m
checking types in script.m
SPECIFIED BUT NOT DEFINED: push;
```

此规则的明显优势在于，它防止程序员指定某事物然后忘记编写代码！

- 3. 任何名称与 abstype 签名中出现的名称匹配的函数定义，其类型必须与签名中声明的类型一致。

```
abstype stack *
with
  emptystack :: stack *
  pop :: stack * -> *
  push :: stack * -> * -> stack *

stack * = [*]

emptystack = []

pop [] = error "empty stack"
pop (x : xs) = x

push xs x = (x, xs)
```

```
compiling script.m
checking types in script.m
abstype implementation error
"push" is bound to value of type: *->*->(**,*)
type expected: [*]->*->[*]->[*]
(line 14 of "script.m")
```

此规则强化了这样一个原则：程序员应首先考虑程序输入和输出类型的性质，再担心编码细节。

- 4. 接口函数定义可以出现在程序的任何位置，但将它们放在声明旁边是明智的编程实践。

### 抽象类型用法

以下会话展示了如何使用 makeNat 函数创建新的 nat 实例。然后使用 natPlus 函数将这两个实例相加：

```
quantity1 = makeNat 3
quantity2 = makeNat 3
```

```
Miranda quantity1
<abstract ob>

Miranda natPlus quantity1 quantity2
<abstract ob>
```

在上述所有情况下，系统响应 `<abstract ob>` 都是新的，指示表示已被隐藏。程序员不会被诱惑去绕过这些原语并尝试直接操作底层类型。这有很大的好处：底层类型和实现细节可以更改，而无需更改任何使用抽象类型原语的应用程序——这通常被称为 _抽象_。

这一点因可用的唯一类型信息是 abstype 的名称这一事实而得到加强：

```
Miranda quantity1 ::
nat
```

请注意，惰性求值的效果是，如果没有用户可以查看的值，则不会实际执行计算。因此，在以下示例中，`(makeNat (-3))` 的 error 函数不会被调用，因为表达式未被求值：

```
Miranda natPlus (makeNat (-3)) (makeNat 3.1)
<abstract ob>
```

隐藏实现意味着访问实际值的唯一方法是通过 `nat` 原语之一。在下面的最后一个示例中，尝试显示 `nat` 的值导致了一些求值，因此 `error` 函数报告无法将负数转换为 `nat`：

```
Miranda natDisplay (natLess quantity1 quantity2)
False
```

```
Miranda natDisplay (natPlus quantity1 quantity2)
6
```

```
Miranda natDisplay (natPlus (makeNat (-3)) (makeNat 3.1))
program error: makeNat : negative input
```

### 练习 7.1

如果使用如下递归底层数据表示 `algnat ::= Zero | Succ algnat`，请为 `nat` 原语提供函数定义。

### 练习 7.2

一个 _日期_ 由日、月和年组成。日期的合法操作包括：创建日期、检查日期是早于还是晚于另一个日期、向日期添加一天以生成新日期、相减两个日期以得到天数、以及检查日期是否在闰年内。为日期提供一个抽象类型声明。

### 7.1.1 多态 abstypes

abstype 也可用于声明新的多态类型；在这种情况下，新类型的名称后面必须跟上将在底层定义中使用的多态类型。以下序列示例对此进行了演示。

双端列表（有时称为序列）可以这样定义：列表前端通常出现的所有操作（:, hd, tl）在列表末端都有镜像操作。提供的基本操作集包括 seqNil（返回空序列），接着是 seqConsL、seqConsR、seqHdL、seqHdR、seqTlL 和 seqTlR（在序列两端提供正常的列表操作）；还提供了 seqAppend 和 seqDisplay 两个函数以方便使用。此类型可以递归定义，也可以如下所示，通过扩展内置列表类型上的操作来定义：

```
abstype sequence *
with
seqNil    :: sequence *
seqConsL  :: * -> (sequence *) -> (sequence *)
seqConsR  :: (sequence *) -> * -> (sequence *)
seqHdL    :: (sequence *) -> *
seqHdR    :: (sequence *) -> *
seqTlL    :: (sequence *) -> (sequence *)
seqTlR    :: (sequence *) -> (sequence *)
seqAppend :: (sequence *) -> (sequence *)
          -> (sequence *)
seqDisplay :: (sequence *) -> [*]

sequence * == [*]

seqNil = []
seqConsL = (:)
seqConsR anyseq item = anyseq ++ [item]

|| etc

seqDisplay s = s
```

### 练习 7.3

完成序列抽象类型的实现。

### 7.1.2 抽象类型的属性

### 约束

对抽象类型的使用施加了五个重要约束：

- 1. 算术运算符不适用于 abstype 的值，无论底层类型如何：

```
Miranda quantity1 + quantity2
type error in expression
cannot unify nat with num
```

- 2. 由于底层抽象类型表示被隐藏，因此无法对抽象类型实例进行模式匹配：

```
wrong_equal_numbers :: nat -> num -> bool
wrong_equal_numbers 0 0
= True
wrong_equal_numbers quantity1 x
= natEqual quantity1 (makeNat x)
```

错误声明
指定 wrong_equal_numbers :: nat -> num -> bool
推断 wrong_equal_numbers :: num -> num -> bool

上述错误之所以发生，是因为常量模式 0 出现在了函数的第一个参数中。作为 nat 类型的值，0 的使用仅限于接口函数；如果 0 出现在其他地方，则它被视为 num 类型的值。

- 3. abstype 的类型名称必须通过类型别名与现有类型名称关联。这定义了 abstype 的底层类型。无法以其他方式定义底层类型——一个潜在的错误是尝试直接将底层类型定义为代数类型。以下第一个示例显示了此错误，第二个示例演示了正确的定义：

