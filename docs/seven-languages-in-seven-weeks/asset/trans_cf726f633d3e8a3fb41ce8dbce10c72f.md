

我们不会在这些定律上花太多时间，但原因很简单。它们允许多种有用的转换而不丢失信息。如果你真的想深入研究，我会尽量为你提供大量参考资料。

理论就讲到这里。让我们构建一个简单的单子。我们将从头开始构建一个，然后用几个有用的单子来结束本章。

## 从头开始构建单子

我们首先需要的是一个类型构造函数。我们的单子将包含一个函数和一个值，如下所示：

```haskell
Download haskell/drunken-monad.hs
module Main where
data Position t = Position t deriving (Show)

stagger (Position d) = Position (d + 2)
crawl (Position d) = Position (d + 1)

rtn x = x
x >=> f = f x
```

单子的三个主要元素是类型容器、return 和 bind。我们的单子是最简单的。类型容器是一个简单的类型构造函数，形式如 `data Position t = Position t`。它所做的只是基于任意类型模板定义一个基本类型。接下来，我们需要一个 return，将函数包装为值。由于我们的单子非常简单，我们只需返回单子本身的值，并使用 `(rtn x = x)` 将其适当包装。最后，我们需要一个 bind，允许我们组合函数。我们的 bind 称为 `>=>`，我们定义它只需用单子中的值调用关联函数 `(x >=> f = f x)`。我们使用 `>=>` 和 `rtn` 而不是 `>>=` 和 `return`，以防与 Haskell 内置的单子函数发生冲突。

请注意，我们还重写了 stagger 和 crawl，以使用我们自制的单子，而不是裸整数。我们可以对我们的单子进行试驾。记住，我们追求的是一种将嵌套转换为组合的语法。修订后的寻宝地图如下：

```haskell
treasureMap pos = pos >=>
    stagger >=>
    stagger >=>
    crawl >=>
    rtn
```

它按预期工作：

```
*Main> treasureMap (Position 0)
Position 5
```

## 单子和 do 表示法

该语法好得多，但你可以轻松想象一些语法糖来进一步改进它。Haskell 的 do 语法正是如此。do 语法在处理 I/O 等问题时特别有用。在以下代码中，我们使用 do 表示法从控制台读取一行，并将同一行反向打印出来：

```haskell
Download haskell/io.hs
module Main where
tryIo = do
    putStr "Enter your name: " ;
    line <- getLine ;
    let { backwards = reverse line } ;
    return ("Hello. Your name backwards is " ++ backwards)
```

请注意，此程序的开头是一个函数声明。然后，我们使用简单的 do 表示法来为单子提供语法糖。这使得我们的程序感觉是有状态的和命令式的，但实际上我们使用的是单子。你需要了解一些语法规则。

赋值使用 <-。在 GHCi 中，你必须用分号分隔行，并将 do 表达式的主体以及其中的 let 表达式放在花括号内。如果有多行，你应该将代码包裹在 { 和 } 中；每行单独一行。现在，你终于可以明白为什么我们称单子的包装构造为 return 了。它将返回值整齐地打包成 do 语法可以吸收的形式。这段代码的行为就像在有状态的命令式语言中一样，但它使用单子来管理有状态的交互。所有 I/O 都被紧密封装，并且必须使用 do 块中的某个 I/O 单子来捕获。

## 不同的计算策略

每个单子都有一个关联的计算策略。我们在醉汉单子示例中使用的恒等单子，只是原样返回你放入的东西。我们用它将嵌套程序结构转换为顺序程序结构。让我们举另一个例子。虽然听起来可能很奇怪，列表也是一个单子，其 return 和 bind (>>=) 定义如下：

```haskell
instance Monad [] where
    m >>= f = concatMap f m
    return x = [x]
```

请记住，单子需要一个容器和一个类型构造函数，一个用于包装函数的 return 方法，以及一个用于解包的 bind 方法。单子是一个类，[] 实例化了它，为我们提供了类型构造函数。接下来，我们需要一个函数来将结果包装为 return。对于列表，我们将函数包装在列表中。要解包，我们的 bind 在列表的每个元素上调用该函数并使用 map，然后将结果连接在一起。concat 和 map 经常按顺序应用，以至于有一个函数可以方便地同时完成这两项操作，但我们也可以轻松地使用 concat (map f m)。

为了让你了解列表单子的实际运作情况，请看下面的 do 表示法脚本：

```
Main> let cartesian (xs,ys) = do x <- xs; y <- ys; return (x,y)
Main> cartesian ([1,2], [3..4])
[(1,3),(1,4),(2,3),(2,4)]
```

我们使用 do 表示法和单子创建了一个简单的函数。我们从 xs 列表中取出 x，从 ys 列表中取出 y。然后，我们返回 x 和 y 的每个组合。从这一点开始，编写密码破解器就很容易了。

```haskell
Download haskell/password.hs
module Main where
crack = do x <- [ 'a'..'c' ] ; y <- [ 'a'..'c' ] ; z <- [ 'a'..'c' ] ;
    let { password = [ x, y, z ] } ;
    if attempt password
    then return (password, True)
    else return (password, False)
attempt pw = if pw == "cab" then True else False
```

在这里，我们使用列表单子来计算所有可能的组合。请注意，在此上下文中，x <- [xs] 意味着“从 [xs] 中取出每个 x”。我们让 Haskell 来处理繁重的工作。到那时，你所要做的就是尝试每个密码。我们的密码被硬编码到 attempt 函数中。我们本可以使用许多计算策略来解决这个问题，例如列表推导式，但这个问题展示了列表单子背后的计算策略。

## Maybe 单子

到目前为止，我们已经看到了恒等单子和列表单子。通过后者，我们了解到单子支持一种核心计算策略。在本节中，我们将探讨 Maybe 单子。我们将使用它来处理一个常见的编程问题：某些函数可能会失败。你可能会认为我们在谈论数据库和通信领域，但其他更简单的 API 也经常需要支持失败的概念。例如，字符串搜索返回字符串的索引。如果字符串存在，返回类型是 Integer。否则，类型是 Nothing。

将此类计算串联起来很乏味。假设你有一个正在解析网页的函数。你想要 HTML 页面、页面中的 body 以及 body 中的第一个段落。你想要编写签名类似于这样的函数：

```haskell
paragraph :: XmlDoc -> XmlDoc
...
body :: XmlDoc -> XmlDoc
...
html :: XmlDoc -> XmlDoc
...
```

它们将支持一个类似于这样的函数：

```
paragraph >=> body (html doc)
```

问题是 paragraph、body 和 html 函数可能会失败，因此你需要允许一个可能是 Nothing 的类型。Haskell 有这样的类型，称为 Just。Just x 可以包装 Nothing 或某些类型，如下所示：

```
Prelude> Just "some string"
Just "some string"
Prelude> Just Nothing
Just Nothing
```

你可以通过模式匹配去掉 Just。因此，回到我们的示例，paragraph、body 和 html 文档可以返回 Just XmlDoc。然后，你可以使用 Haskell 的 case 语句（其工作方式类似于 Erlang 的 case 语句）和模式匹配来得到类似这样的内容：

```
case (html doc) of
    Nothing -> Nothing
    Just x -> case body x of
        Nothing -> Nothing
        Just y -> case paragraph y of
            Nothing -> Nothing
            Just z -> Just z
```

考虑到我们想要编写 paragraph >=> body (html doc)，这个结果非常令人不满意。我们真正需要的是 Maybe 单子。定义如下：

```haskell
data Maybe a = Nothing | Just a

instance Monad Maybe where
    return x = Just x
    Nothing >>= f = Nothing
    (Just x) >>= f = f x
...
```

我们要包装的类型是一个类型构造函数 Maybe a。该类型可以包装 Nothing 或 Just a。

