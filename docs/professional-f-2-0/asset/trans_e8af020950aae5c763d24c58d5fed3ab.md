

```
http://weather.yahoo.com/forecast/USIL1019_f.html<link>
<pubDate>Sun, 20 Dec 2009 4:44 pm CST</pubDate>
<yweather:condition text="Cloudy" code="26" temp="27" date="Sun, 20 Dec 2009
4:44 pm CST" />
</description><![CDATA[
<img src="http://l.yimg.com/a/i/us/we/52/26.gif"/><br />
<br>Current Conditions:<br />
Cloudy, 27 F<BR />
<BR />Forecast:<br /><BR />
Sun - Light Snow Early: High: 29 Low: 23<br />
Mon - Light Snow Early: High: 25 Low:<br />
<br />
<a href="http://us.rd.yahoo.com/dailynews/rss/weather/Romeoville__IL/
http://weather.yahoo.com/forecast/USIL1019_f.html">Full Forecast at Yahoo!
Weather</a></BR></BR>
[provided by <a href="http://www.weather.com">The Weather Channel</a>)]<br/>
]]></description>
<pubDate>Sun" date="20 Dec 2009" low="23" high="29"
text="Light Snow Early" code="14" />
<yweather:forecast day="Mon" date="21 Dec 2009" low="25" high="28"
text="Cloudy" code="26" />
<guid isPermaLink="false">USIL1019_2009_12_20_16_44_CST</guid>
</item>
</channel>
</rss>
```

虽然手动阅读整个请求并解析它可能是一个有趣的练习，但使用 F# 的 LINQ to XML 为我们提供了一种更简单的方法来完成此任务。首先，从 LINQ to XML 将 URL 的结果读入 XDocument：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
```

当你拥有有效的 XDocument 引用时，开始读取 XML 最简单的方法就是检查元素并对其进行一些操作：

```
let readTheElements =
    weatherXml.Elements()
    |> Seq.iter ( fun e -> do printfn "%s" e.Value )
```

前面的函数获取文档根级别的所有元素（在此示例中，为顶层 RSS 源中的单个元素），并将其输出到标准输出（在此示例中为控制台）。这不仅包括文档顶层的元素，还包括所有层级的元素。元素序列被传递给 Seq.iter，它将该函数应用于序列中的每个 XElement。应用于每个元素的函数获取该元素，将其打印到屏幕上，并返回 unit。

当然，以这种方式针对 XML 进行查询时，经常会出现关于元素顺序的问题。在前面的示例中，顺序与任务无关，因此未指定。话虽如此，由于 XML 的顺序通常由生成 XML 的网站的实现特定因素控制，因此依赖文档中的隐式顺序通常不是个好主意。如果我们想控制处理顺序，首选方法是获取 Elements() 返回的序列，并使用适当的显式排序函数通过 Seq.orderBy 处理结果。

当然，我们当然可以通过仅仅读取 XML 并以某种方式对其进行处理来完成许多有趣的工作，但 LINQ to XML 的真正威力在于其查询能力。事实上，如果你只是读取 XML 并使用 `for` 循环和 `if` 语句自行编写查询，那么你并未真正利用 F# 或 LINQ to XML 的威力来使代码更具可读性和效率。

## 查询

LINQ-to-XML 的构建目的就是使查询 XML 文档的代码更具可读性。回顾之前访问包含即将发布的天气预报的 URL 并将其解析为 XML 文档以供进一步使用的简短 F# 代码片段：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
```

前面的语句创建了一个 weatherXml 函数，该函数返回表示伊利诺伊州 Romeoville 天气预报的 XDocument。XDocument 是大多数 LINQ-to-XML 操作的根，并具有从各种不同来源创建 XDocument 实例的工厂方法：

| 方法 | 用途 |
|---|---|
| XDocument.Load | 基于 URL、TextReader、XmlReader 或流创建 XDocument。 |
| XDocument.Parse | 基于 XML 内容字符串创建 XDocument。 |

生成的 XDocument 提供了可用于进一步查询的基础。例如，要生成本地命名空间中元素名称为 forecast 的所有元素序列，我们对 XDocument 的后代 XElements 应用筛选器，使用 Seq.filter 高阶函数：

![](img/1a8325e3442402ea66a50047eacf6e46_312_0.png)

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
let forecasts =
    weatherXml.Descendants()
    |> Seq.filter (fun e -> e.Name.LocalName = "forecast" )
```

weatherXml 返回的对象上的 Descendants() 方法返回给定元素下方的所有 XElement 序列。在 XDocument 上调用时，该序列表示特定 XDocument 中的所有 XElement。

如果我们接下来假设要查找所有 forecast 元素的所有属性，这可以通过再管道化两行代码轻松完成：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
let allForecastAttributes =
    weatherXml.Descendants()
    |> Seq.filter ( fun(e) -> e.Name.LocalName = "forecast" )
    |> Seq.collect ( fun(e) -> e.Attributes() )
```

Seq.map 从每个元素收集属性，其结果是一个序列的序列，包含各个 forecast 元素的所有属性。思考该行结果的一个好方法是想象一系列属性堆，每个堆都与其来源元素相关。下一行 Seq.concat 将所有属性放入单个属性序列中，将所有单独的“堆”堆叠成一个属性堆栈。

从此，我们可能只关心与预报中的低温或高温相关的属性。要收集这些属性，我们添加以下内容：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
let allHighAndLowAttributes =
    weatherXml.Descendants()
    |> Seq.filter ( fun(e) -> e.Name.LocalName = "forecast" )
    |> Seq.collect ( fun(e) -> e.Attributes() )
    |> Seq.filter ( fun(a) -> a.Name.LocalName = "high" ||
    a.Name.LocalName = "low" )
```

allHighAndLowAttributes 函数返回一个 XAttribute 对象序列，即名为 "high" 和 "Low" 的属性，用于计算 Yahoo 天气服务提供的所有预报的预期平均温度。从此，如果我们想计算平均值，只需将值从字符串转换为 double，然后计算平均值即可：

```
let weatherXml =
    "http://weather.yahooapis.com/forecastrss?w=2484280" |>
    XDocument.Load
let averageForecastTemp =
    weatherXml.Descendants()
    |> Seq.filter ( fun(e) -> e.Name.LocalName = "forecast" )
    |> Seq.collect ( fun(e) -> e.Attributes() )
    |> Seq.filter ( fun(a) -> a.Name.LocalName = "high" ||
    a.Name.LocalName = "low" )
    |> Seq.map ( fun(a) -> a.Value |> Double.Parse )
    |> Seq.average
```

此处添加了两条语句。首先，`Seq.map` 语句获取每个属性的 `Value` 属性并将其解析为 double。出于清晰起见，这里假设属性值为数字；我们也可以使用 `Double.TryParse` 来筛选掉任何非数值属性。

添加的第二条语句将生成的 double 值取平均，使用 `Seq.average`。

当然，这段代码的可读性和可重用性还有很大提升空间，因此对函数进行更恰当的命名并移除 URI 中的魔法数字，快速重构后的代码如下：

```
let getYahooWeather id =
    let weatherXml =
        sprintf "http://weather.yahooapis.com/forecasts?w=%d" id |>
        XDocument.Load
    let byForecastElements (e:XElement) =
        e.Name.LocalName = "forecast"
    let elementToAttributes (e:XElement) =
        e.Attributes()
    let eHighTemp =
        a.High.[0]
    let eLowTemp =
        a.Low.[0]
    let attributeLocalName = "high" |> a.Name.LocalName = "Low"
    let attributeValueToDouble (a:XAttribute) =
        a.Value |> Double.Parse
    let averageForecastTemp =
        weatherXml.Descendants()
        |> Seq.filter byForecastElements
        |> Seq.collect elementToAttributes
        |> Seq.filter byHighAndLowAttributes
        |> Seq.map attributeValueToDouble
        |> Seq.average
    averageForecastTemp
let avgRomeovilleTmp = 2484280 |> getYahooWeather
printfn "Avg Forecast Temp for Romeoville, IL is %g" avgRomeovilleTmp
Code snippet XmlDemo.fs
```

虽然最后这一步并未为查询增加太多功能，但它确实使查询的操作更易于理解。它还提供了一种手段，或许可以利用构建此查询所用的部分来组合其他查询。

## 处理

当然，仅从某个来源获取预报并重新发布并不十分有用。许多处理 XML 的应用程序希望以某种方式处理 XML，以给原始文档增加价值。

在此用例中，目标是获取伊利诺伊州 Romeoville 的天气信息，并添加一些关于此类“度假胜地”的有用信息。让我们再次编写一个函数，根据地点的 Yahoo “Where on Earth ID”创建天气 XDocument：

