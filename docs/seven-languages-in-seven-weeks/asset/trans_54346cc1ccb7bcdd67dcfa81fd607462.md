

函数。然后，我们使用偏应用函数将一个一次接受多个参数的函数（f (x, y)）转换为一个一次接受一个参数的函数（f(x)(y)）。我们了解到在 Haskell 中，所有函数都是柯里化的，这解释了 Haskell 函数接受多个参数时的类型签名。例如，函数 f x y = x + y 的类型签名是 f :: (Num a) => a -> a -> a。

我们还学习了函数组合，这是一种将一个函数的返回值作为另一个函数输入的过程。我们可以通过这种方式有效地将函数串联起来。

最后，我们使用了惰性求值。我们能够定义构建无限列表的函数，这些列表将按需处理。我们以这种方式定义了斐波那契数列，并且还使用与惰性序列的组合来轻松生成新的惰性序列。

## 第 2 天 自学

### 查找：

- 可用于列表、字符串或元组的函数
- 对列表进行排序的方法

### 练习：

- 编写一个排序函数，接受一个列表并返回已排序的列表。
- 编写一个排序函数，接受一个列表和一个比较其两个参数的函数，然后返回已排序的列表。
- 编写一个 Haskell 函数将字符串转换为数字。字符串应采用 $2,345,678.99 的形式，并且可能带有前导零。
- 编写一个函数，接受参数 x 并返回一个惰性序列，该序列从 x 开始每隔三个数取一个。然后，编写一个函数，从 y 开始包含每隔五个数取一个。通过组合这些函数，返回从 x + y 开始每隔八个数取一个。
- 使用偏应用函数定义一个返回数字一半的函数，以及另一个在任何字符串末尾追加 \n 的函数。

如果你在寻找更有趣的挑战，这里有一些更具要求的问题：

- 编写一个函数来确定两个整数的最大公约数。
- 创建一个素数的惰性序列。
- 在适当的单词边界处将长字符串拆分为单独的行。
- 为上一个练习添加行号。
- 在上述练习中，添加函数以使用空格将文本左对齐、右对齐和完全对齐（使两边边缘笔直）。

## 8.4 第 3 天：心灵融合

在《星际迷航》中，斯波克有一种特殊的天赋，他称之为心灵融合，可以与角色建立连接。Haskell 爱好者经常声称与他们的语言有这种连接。对他们中的许多人来说，最能赢得尊重的语言特性是类型系统。花了这么多时间与这种语言相处后，我轻易就能看出为什么这是真的。类型系统足够灵活和丰富，可以推断我的大部分意图，除非我需要它，否则不会妨碍我。在构建函数时，我也能获得一次理智检查，尤其是那些组合函数的抽象函数。

### 类和类型

Haskell 的类型系统是其最强大的特性之一。它允许类型推断，因此程序员不需要承担更沉重的责任。它也足够健壮，可以捕捉即使是微妙的编程错误。它是多态的，意味着你可以以相同的方式处理同一类型的不同形式。在本节中，我们将查看一些类型示例，然后构建一些我们自己的类型。

### 基本类型

让我们用一些基本类型来回顾你迄今所学的内容。首先，我们将在 shell 中打开类型选项：

```
Prelude> :set +t
```

现在，我们将看到每个语句返回的类型。尝试一些字符和字符串：

```
Prelude> 'c'
'c' :: Char
it :: Char
Prelude> "abc"
"abc"
it :: [Char]
Prelude> ['a', 'b', 'c']
"abc"
it :: [Char]
```

it 始终会给出你键入的最后一个值，你可以将 :: 读作 is of type。对于 Haskell，字符是一种原始类型。字符串是字符数组。无论你如何表示字符数组，是用数组还是用双引号，都无关紧要。对于 Haskell，这些值是相同的：

```
Prelude> "abc" == ['a', 'b', 'c']
True
```

还有几种其他原始类型，例如：

```
Prelude> True
True
it :: Bool
Prelude> False
False
it :: Bool
```

随着我们深入研究类型，这些想法将帮助我们了解实际发生的情况。让我们定义一些我们自己的类型。

### 用户定义的类型

我们可以使用 data 关键字定义自己的数据类型。最简单的类型声明使用一组有限的值。例如，Boolean 将这样定义：

```
data Boolean = True | False
```

这意味着类型 Boolean 将只有一个值，要么是 True，要么是 False。我们可以用同样的方式定义自己的类型。考虑这个简化的扑克牌副本，包含两种花色和五种等级：

```
Download haskell/cards.hs
module Main where
data Suit = Spades | Hearts
data Rank = Ten | Jack | Queen | King | Ace
```

在此示例中，Suit 和 Rank 是类型构造函数。我们使用 data 来构建新的用户定义类型。你可以这样加载模块：

```
*Main> :load cards.hs
[1 of 1] Compiling Main             ( cards.hs, interpreted )
Ok, modules loaded: Main.
*Main> Hearts
```

```
<interactive>:1:10:
    No instance for: (Show Suit)
    arising from a use of `print' at <interactive>:1:0-5
```

哎呀！发生了什么？Haskell 基本上在告诉我们，控制台正在尝试显示这些值但不知道如何显示。在声明用户定义数据类型时，有一种简写方法可以派生 show 函数。它是这样工作的：

```
Download haskell/cards-with-show.hs
module Main where
data Suit = Spades | Hearts deriving (Show)
data Rank = Ten | Jack | Queen | King | Ace deriving (Show)
type Card = (Rank, Suit)
type Hand = [Card]
```

请注意，我们向系统中添加了几个别名类型。Card 是一个带有等级和花色的元组，而 Hand 是一张牌列表。我们可以使用这些类型来构建新函数：

```
value :: Rank -> Integer
value Ten = 1
value Jack = 2
value Queen = 3
value King = 4
value Ace = 5
cardValue :: Card -> Integer
cardValue (rank, suit) = value rank
```

对于任何纸牌游戏，我们需要能够分配卡片的等级。这很简单。花色实际上不起作用。我们只需定义一个计算 Rank 值的函数，然后再定义一个计算 cardValue 的函数。以下是该函数的实际运行情况：

```
*Main> :load cards-with-show.hs       ( cards-with-show.hs, interpreted )
[1 of 1] Compiling Main             ( cards-with-show.hs, interpreted )
Ok, modules loaded: Main.
*Main> cardValue (Ten, Hearts)
1
```

我们正在处理用户定义类型的复杂元组。类型系统使我们的意图保持清晰，因此更容易推理正在发生的事情。

### 函数和多态

之前，你见过一些函数类型。让我们看一个简单的函数：

```
backwards [] = []
backwards (h:t) = backwards t ++ [h]
```

我们可以为该函数添加一个类型，如下所示：

```
backwards :: Hand -> Hand
...
```

这将把 backwards 函数限制为仅适用于一种列表，即卡片列表。我们真正想要的是这个：

```
backwards :: [a] -> [a]
backwards [] = []
backwards (h:t) = backwards t ++ [h]
```

现在，该函数是多态的。[a] 表示我们可以使用任何类型的列表。这意味着我们可以定义一个接受某个类型 a 的列表并返回同一类型 a 的列表的函数。通过 [a] -> [a]，我们构建了一个与我们的函数配合使用的类型模板。此外，我们告诉编译器，如果你从一个整数列表开始，该函数将返回一个整数列表。Haskell 现在有足够的信息来让你诚实。

让我们构建一个多态数据类型。这是一个构建具有三个相同类型点的三元组的类型：

```
Download haskell/triplet.hs
module Main where
data Triplet a = Trio a a a deriving (Show)
```

左侧是 data Triplet a。在此示例中，a 是一个类型变量。因此，现在任何相同类型的三元组元素都将是 Triplet a 类型。看一下：

```
*Main> :load triplet.hs
[1 of 1] Compiling Main             ( triplet.hs, interpreted )
Ok, modules loaded: Main.
*Main> :t Trio 'a' 'b' 'c'
Trio 'a' 'b' 'c' :: Triplet Char
```

我使用数据构造函数 Trio 来构建一个三元组。我们将在下一节中更多地讨论数据构造函数。根据我们的类型声明，结果是一个 Triplet a，或者更具体地说，是一个 Triplet char，并将满足任何需要 Triplet a 的函数。我们构建了一个完整的类型模板，描述任何三个类型相同的元素。

### 递归类型

你也可以拥有递归类型。例如，考虑一棵树。有几种方法可以做到这一点，但在我们的树中，值位于叶子节点。因此，一个节点要么是叶子，要么是树的列表。我们可以这样描述树：

```
Download haskell/tree.hs
module Main where
data Tree a = Children [Tree a] | Leaf a deriving (Show)
```

