

- 大衣
- 雨衣
- 冲锋衣
- 防弹衣

Code snippet ForecastModel.fs

```
type Forecast with Attire() =
    member forecast.ToAttire() =
        match forecast.AverageTemperature,forecast.Skies with
        | temp,sky when temp > 75.0 && sky = Sunny || sky = PartlyCloudy -> Bikini
        | temp,sky when temp > 65.0 && sky = Sunny || sky = PartlyCloudy -> Normal
        | temp,sky when temp > 50.0 && sky = Sunny || sky = PartlyCloudy -> LightJacket
        | temp > 45.0 && sky = Sunny || sky = PartlyCloudy -> LightJacket
        | _,Rain -> Raincoat
        | temp when temp < 20.0 -> Parka
        | _,Hurricane -> Coat
        | _,Snow -> Parka
        | Zombies -> BodyArmor
        | _ -> Coat //when in doubt, wear a coat...
```

Code snippet ForecastModel.fs

从 `Forecast` 到 `Attire` 的转换是基于将适当的 `AverageTemperature` 和 `Skies` 组合映射到适当的 `Attire`。因此，在温度超过 75 且至少为 `PartlyCloudy` 天空的情况下，推荐将是 `Bikini`。还有各种其他建议，包括在 `Zombies` 发生时的 `BodyArmor`。

请注意，在模型定义中稍后重新打开 `Forecast` 类型，在此情况下，是为了添加新行为。在 F# 中这并不罕见，因为经常需要添加一个使用早先未知类型的方法，这是由于顺序求值造成的。（请记住，类型在定义之前不能使用。）

对于一个模拟天气预报和着装建议的简单网站来说，这当然是一个很好的起步模型。有了这个基础，下一阶段是继续实现一个可以从中检索预报的仓库。

## 创建仓库

仓库通常被视为可用于填充领域的信息来源。在许多应用程序中，仓库可以采用关系数据库的形式，例如 Postgres、MS SQL Server 或 Oracle。CouchDB、MongoDB、db4o 等也是仓库的绝佳候选者。

无论选择何种技术，领域对象都不应需要知道它。也就是说，它们应该是**持久化无知**的。考虑到存储领域创新速度的加快，以及未来可能想要将例如 SQL Server 仓库替换为更偏向云端的技术的可能性日益增加，这一点尤为重要。

然而，在此情况下，不需要传统数据存储。简单的“Forecast’R”网站仅使用各种 Yahoo API 来收集天气和位置信息。仓库方法的签名如下：

![](img/1a8325e3442402ea66a50047eacf6e46_336_0.png)

```
namespace FS#arp.Book.Repositories
open System
open System.Xml.Linq
open FS#arp.Book.Models

type YahooForecastRepository() =
    static member GetForecastByLocation locationName =
```

Code snippet ForecastRepository.fs

## 检索“地球上的位置 ID”

当然，目标是根据位置名称检索单个预报。第 20 章提供了一种基于 Yahoo“地球上的位置 ID”（WOEID）从天气预报中收集信息的方法，但仅为了保持简单而提供了该 ID 的特定数字。然而，此应用程序需要根据文本位置查询获取此类 ID，才能派上用场。因此，仓库例程中的第一行：

```
let yahooWhereOnEarthIds =
    YahooForecastRepository.GetWhereOnEarthIdsByLocation locationName
```

有关 Yahoo“地球上的位置 ID”的更多信息，请访问 developer.yahoo.com/geo/geoplanet/。

此例程预计将返回一个或多个“地球上的位置 ID”。在此情况下，它被实现为仓库的静态成员，因为仓库本身没有状态。实现如下：

![](img/1a8325e3442402ea66a50047eacf6e46_336_1.png)

```
static member GetWhereOnEarthIdsByLocation locationName =
// visit http://developer.yahoo.com/geo/geoplanet/ to get your
// own appid
let appid = ""
let yahooUrlLookup =
    sprintf "http://where.yahooapis.com/v1/places.q('%s')?appid=%s"
    locationName appid
let locationsDoc =
    XDocument.Load
let yahooWhereOnEarthIds =
    locationsDoc.Descendants()
    |> Seq.filter (fun e -> e.Name.LocalName = "woeid")
    |> Seq.map (fun e -> e.Value |> Int32.Parse)
yahooWhereOnEarthIds
```

Code snippet ForecastRepository.fs

撰写本文时，Yahoo Geoplanet API 的工作方式是向特定 URL 发送简单的 HTTP GET 请求。例如，如果要查找新泽西州的 WOEID，请向以下示例发出 HTTP GET 请求：

```
http://where.yahooapis.com/v1/places.q('New Jersey')?appid=YourAppID
```

在此示例中，将 YourAppID 替换为由 Yahoo Geoplanet 服务预配的您的 ID。

返回的是包含大量有关新泽西州信息的 XML 内容。然而，要求是忽略其中的大部分信息，仅返回响应中与“地球上的位置 ID”相关的一组整数。文件本身包含一组本地名称为 woeid 的元素，每个元素（可能有多个）都包含感兴趣的整数。按 LocalName 过滤，然后解析为 Int32 后，将返回与位置相关的“地球上的位置 ID”序列。

## 从“地球上的位置 ID”到天气内容

主仓库例程的接下来四行允许检索与 GetWhereOnEarthIdsByLocation 返回的第一个“地球上的位置 ID”相关的特定文档：

```
static member GetForecastByLocation locationName =
    let yahooWhereOnEarthIds =
        YahooWeatherRepository.GetWhereOnEarthIdsByLocation locationName
    let firstWoeid = id
    let yahooWeatherRSSUrl =
        sprintf "http://weather.yahooapis.com/forecastrss?w=%d" id
    yahooWeatherRSSUrl |> XDocument.Load
    let weatherDoc = yahooWhereOnEarthIds |> Seq.head |> getForecastDoc
```

第一步是实现一个作用域限定为 GetForecastByLocation 的名为 getForecast-Doc 的函数。它接受一个 id，预计是指“地球上的位置 ID”的整数。下一步是通过将公共 Yahoo Weather 预报 RSS URL 模板与“地球上的位置 ID”组合来构建 URL。接下来，将构建的 URL 传递给 XDocument.Load，它提供与给定“地球上的位置 ID”相关的 Yahoo Weather 内容。

最后一行是调用在前三行中定义的函数的地方。从“地球上的位置 ID”序列开始，取出第一个（做出行政决策，即第一个结果最可能是用户想要的），并将其传递给 getForecastDoc 函数，结果是一个包含可用于填充预报领域的天气信息的 XDocument。

## 挖掘内容

例程的下一组行使用第 20 章开发的技能来深入内容并查找有关天气的信息：

![](img/1a8325e3442402ea66a50047eacf6e46_338_0.png)

```
let firstLocationElement (elems:seq<XElement>) =
    elems |> Seq.filter (fun e -> e.Name.LocalName = "location") |> Seq.head
let locationNameFromElement (elem:XElement) =
    XmlHelpers.getAttr elem "city" + ", " +
    XmlHelpers.getAttr elem "region" + ", " +
    XmlHelpers.getAttr elem "country"
let currentConditions (elems:seq<XElement>) =
    let findFirstConditionElement (elems:seq<XElement>) =
        elems |> Seq.filter (fun e -> e.Name.LocalName = "condition") |> Seq.head
    let conditionText =
        XmlHelpers.getAttr (findFirstConditionElement elems) "text"
        |> YahooForecastRepository.ForecastTextToSkyType
    let averageTemperatures (elems:seq<XElement>) =
        elems
        |> Seq.map (fun e -> e.Attributes())
        |> Seq.concat
        |> Seq.filter (
            fun a -> a.Name.LocalName = "low" || a.Name.LocalName = "high")
        |> Seq.map (fun a -> a.Value) |> Double.Parse
        |> Seq.average
```

Code snippet ForecastRepository.fs

要填充领域，需要当前条件指定的位置名称和平均温度。前面的行使用 LINQ to XML 来收集所需信息。

从领域角度来看，这里唯一真正有趣的事情是，API 提供的原始文本被转换为天气的领域语言。此转换通过 YahooForecastRepository.ForecastTextToSkyType 进行：

![](img/1a8325e3442402ea66a50047eacf6e46_338_1.png)

```
static member private ForecastTextToSkyType (text:string) =
    match text with
    | t when t.Contains "Partly Cloudy" -> SkyType.PartlyCloudy
    | t when t.Contains "Rain" -> SkyType.Rain
    | t when t.Contains "Snow" -> SkyType.Snow
    | t when t.Contains "Hurricane"
    || t.Contains "Tropical Storm" -> SkyType.Hurricane
    | t when t.Contains "Overcast" -> SkyType.Overcast
    | _ -> SkyType.Zombies
```

Code snippet ForecastRepository.fs

这允许将任意字符串转换为给定的 SkyType，最终成为着装建议的基础。此示例从少量映射开始，提供了良好的起点。将此包含在仓库中是一个选择，因为此特定映射可能特定于此仓库。其他存储库（例如，某些外语天气服务）可能有代表不同 SkyType 值的不同术语。

