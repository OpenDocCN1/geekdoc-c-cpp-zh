

## 11.3 在运行时捕获错误

虽然你可能会在静态分析阶段竭尽全力避免错误，但错误不可避免地会混入你的生产代码中。从技术角度讲，运行时错误发生在动态求值阶段。这类错误发生的原因多种多样。你可能会调用一个 Web 服务，却发现服务已宕机。你的函数调用将返回一个空序列（或者某种错误页面），这反过来可能导致代码中下一个函数崩溃。如果你不在动态求值阶段采取措施处理错误，你的程序将停止运行，并向用户报告错误。这显然是非常不可取的。如果你自己都难以解读 XQuery 错误，不妨想象一下你的用户会有何感受。幸运的是，有方法可以防范运行时错误。我们将在本小节中探讨这些方法。

让我们先介绍一个有助于模拟动态错误的函数：`fn:error()`。顾名思义，这个函数允许我们在代码中引发错误。我们是否应该将这个函数放入用户定义的函数中，看看调用它时会发生什么？让我们假设我们正在编写一个从网站获取数据的函数：

```
xquery version "3.1";
```

```
declare function local:fetch-data($URI as xs:string)
as document-node()
{
 fn:error()
};
```

```
local:fetch-data(
 "https://archive.org/metadata/heirofredclyffe00yong"
)
```

这个表达式声称要调用互联网档案馆的一个 Web 服务，以检索我们之前处理过的一卷书（夏洛特·M·扬的《红衣佳人》）的元数据。然而，该函数只是抛出一个错误。运行这段代码时会发生什么，在一定程度上取决于你的 XQuery 处理器。所有处理器都应指示错误代码为 FOER0000，这代表一个未识别的错误。通常，XQuery 处理器还会指示错误是因为我们调用了 `fn:error()` 函数。

既然我们知道如何触发运行时错误，那么我们该如何优雅地处理它们，而不是向你和你的用户显示难以理解的错误消息呢？XQuery 提供了一种名为 `try/catch` 的表达式，用于处理运行时错误以及由任何类型的不匹配引起的错误（如果你的 XQuery 处理器在静态分析阶段没有已经将其标记出来）。`try/catch` 表达式由两个子句组成：`try` 和 `catch`。`try/catch` 表达式允许你 `try` 一个表达式，如果它按预期返回一个值，则正常继续。然而，如果 `try` 子句中的表达式导致错误，则会对 `catch` 子句中的表达式求值。

下面是如何在上面的示例中添加 try/catch 表达式。我们只需复现函数调用，并假设函数本身未做更改。

```
try
{
  local:fetch-data (
    "https://archive.org/metadata/
    heirofredclyffe00yong"
  )
}
catch *
{
  "I caught an error!"
}
```

如你所见，我们将函数调用包装在 `try` 子句中，并在 `catch` 子句内放置一个表达式，如果 `try` 子句中的表达式返回错误，则会对该表达式求值。星号（*）表示我们希望这个 `try` 子句捕获每一种错误。我们稍后将讨论如何捕获特定类型的错误。但通过捕获每一种可能的错误，可以轻松入门。

如果对这个表达式求值，我们将收到消息 "I caught an error!"。一方面，这很棒。我们的程序不再崩溃；它只是以一条友好的消息停止。另一方面，从这条消息中并不清楚到底出了什么问题。Web 服务是否返回了乱码数据？我们是否提供了格式错误的 URL？还是发生了其他事情？

使用 try/catch 表达式时，你可以获取大部分这些信息。每当发生错误并调用 catch 子句时，处理器都会捕获有关该错误的信息，并通过几个预定义变量提供给你。你可以在 XQuery Recommendation.10 中查看错误变量的完整列表。在这里，我们将关注七个变量中的两个：$err:code 和 $err:description。通过在 catch 子句中使用这些变量，你可以提供关于最初出错原因的更丰富信息。请考虑我们的 try/catch 表达式的以下版本：

```
try
{
    local:fetch-data (
        "https://archive.org/metadata/
        heirofredclyffe00yong"
    )
}
catch *
{
    "I caught this error: " || $err:code ||
    " with this description: " || $err:description
}
```

这个表达式将输出以下消息：I caught this error: err:FOER0000 with this description: Halted on error (). 现在我们至少对发生了什么有了一些了解。

当然，我们并未模拟 Web 服务未响应我们的请求时会发生的真实错误。我们可以通过向 `fn:error()` 函数添加信息来解决这个问题。`fn:error()` 函数有一个变体，接受两个额外参数：错误代码和错误描述。这里我们编写了一个函数版本，用于模拟从 Web 服务检索资源失败的情况。我们将从 XPath 和 XQuery 函数与运算符规范中借用一个现有的错误代码和一个合适的描述。¹

```
fn:error(xs:QName("err:FODC0002"), "Error retrieving resource.")
```

如果我们将此放入代码的适当位置，将收到一条更真实的失败消息：I caught this error: err:FODC0002 with this description: Error retrieving resource。

不过，我们还没有结束。我们可以调整 try/catch 表达式，使其只捕获我们预期并希望处理的那种错误。为此，我们用错误代码替换星号。

```
try
{
    local:fetch-data(
        "https://archive.org/metadata/
        heirofredclyffe00yong"
    )
}
catch err:FODC0002
{
    "Hey! Something weird happened with the web service. I
    couldn't connect or the data came out mangled.
    Maybe you should check your web request or ping the
    web service provider."
}
```

请注意，我们没有将错误名称放在引号内。鉴于我们知道这个 catch 子句将接收的确切错误类型，我们可以编写更具体、不那么通用的错误消息。

你可以编写多个 catch 子句来处理不同的错误。如果函数调用有多种出错方式，你可以添加更多 catch 子句来处理每个错误代码。你还可以添加一个带星号的最终 catch 子句，以处理你尚未处理的任何其他错误。如果这样做，请确保将该子句放在最后；如果放在第一位，它将捕获所有内容。

```
catch err:FODC0002 { "The web service failed." }
catch * { "Something else happened!" }
```

然而，你可能不想处理每一个错误。通常，最好只为你能预见到会因特定情况而发生的错误编写 catch 子句。如果你不了解导致错误的情况，那么你可能不应该编写代码来处理它，因为该错误可能在你的程序中产生其他意想不到的后果。换句话说，你可能只是想让程序崩溃，以便了解崩溃的原因。如果你想保护用户免受这类崩溃的影响，你可以始终在应用程序的主函数中添加一个 try/catch 块，将其重定向到一条友好的通知，指出发生了意外错误。

汇总以上内容，下面是我们的局部函数以及调用它的 try/catch 表达式：

```
xquery version "3.1";

declare function local:fetch-data($URI as xs:string)
as document-node()
{
  fn:error(xs:QName("err:FODC0002"), "Error retrieving resource.")
};

try { local:fetch-data(
  "https://archive.org/metadata/heirofredclyffe00yong"
) }
catch err:FODC0002 { "The web service failed." }
catch * { "Something else happened!" }
```

错误处理还有更多内容你可能希望探索。其中，你可以为特定

