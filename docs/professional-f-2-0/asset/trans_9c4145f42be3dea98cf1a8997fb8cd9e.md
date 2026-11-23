
订阅，可能会按优先级限流，或基于安全角色提供有限访问权限。
通过构建服务，所有这些场景都是可能的。而这些服务也可以使用 F# 构建。

## 摘要

本章利用 F# 的强大功能来构建丰富、动态且响应迅速的 Silverlight 应用程序。目前，F# Silverlight 应用程序模板的工具有限，但可以使用 C# 或 VB Silverlight 应用程序模板将所有重要代码委托给 F# Silverlight 库。因为 Microsoft 为 Silverlight 实现了 FSharp.Core.dll（F# 运行时），F# 代码可以在包括 Macintosh OS、Firefox 和 Google Chrome 浏览器在内的多种操作系统上的多种浏览器中运行。Silverlight 是一个灵活的应用程序框架，适用于公共 Web 应用程序和企业应用程序。因为 Silverlight 是客户端技术，它可以轻松部署在任何 Web 服务器上，包括 Linux 和基于 UNIX 的系统。只要用户在浏览器中安装了 Silverlight 插件，他们就可以充分利用它提供的所有功能。这就是为什么 Silverlight 被用于从奥运会转播到金融顾问实时仪表板的各种场景。F# 和 Silverlight 合在一起是一对强大的组合。

## 服务

### 本章内容

- 定义服务协定
- 托管 F# 服务
- 实现协定
- 消费服务

令人惊讶的是，即使在 2010 年出版时，当前生产中的大多数应用程序也倾向于通过创建多余耦合的机制与其他系统进行交互。仍然常见的机制包括文件轮询（系统 A 轮询 FTP 服务器，直到系统 B 在正确位置放置一个文件）和共享数据库。前者是浪费的，后者随着系统的增长和演变会带来各种痛苦。共享数据库尤其糟糕，因为它们通常是一扇“无保护的门”，数据可以在没有任何验证或业务规则的情况下进入。它们还实际上变成了一个巨大的 API，每个表、每个列和每个行都增加了在进行更改时必须测试的范围。

### 概述

为了避免这种命运并为互操作提供更好的替代方案，面向服务架构（SOA）应运而生。开发服务以在平台之间提供接口，以便我们可以将系统的功能开放给其他系统，同时保持这些系统的完整性。服务可以采用 Web 服务的形式，但它们并不总是需要通过 Web 提供，这一理念在 Microsoft Windows Communication Foundation 中得到了深度支持。服务的形式不如它所做的事情重要，关键是要以正确的方式编写它，使其相关（满足业务需求）、可重用、可扩展且安全。

许多服务的一个重要方面是，在其他条件相同的情况下，无状态服务优于有状态服务。正如本书多次强调的那样，F# 非常适合不需要状态的应用程序。在服务领域，几乎从不需要状态。即使在有状态服务的情况下，状态也通常持久化在应用程序数据库或某种状态服务器中，以便如果下一个请求来自不同的服务器，它可以获取上下文并继续工作。这使得 F# 程序特别适合面向服务的应用程序，如第 21 章所指出的，该章比较了通过 HTTP 提供 HTML 的服务和通过应用程序服务边界上的其他协议提供其他内容（无论是 XML、JSON 还是其他内容）的服务。

本章重点介绍在 F# 中实现服务。特别关注使用 F# 在 WCF 中定义服务协定、实现协定，并通过基于 F# 的领域模型来履行这些协定。接着介绍如何配置和托管服务。最后，它展示了基于 F# 的服务消费示例。

## 基于 F# 的天气服务

尽管提供预报的基本网站可能有一定用处，但天气数据在其他系统中可能有其他用途，这并非不可想象。例如，假设需要一项服务来提醒佛罗里达州的农民保护他们的柑橘作物。这样的系统可能希望调用一个天气服务，该服务对短期内的预期温度进行平均，以便作物可以在合理的提前量内得到保护。

### 服务协定

就像使用测试来确保开发“以终为始”（向斯蒂芬·柯维致歉）被视为良好实践一样，在编写服务时也有必要这样做。换句话说，在编写实现代码之前，询问_此服务应该做什么_是有帮助的。

为此，首先假设该服务应向用户提供天气预报信息，包括预期平均温度、推荐着装和预期天气等项目。如果已知所需内容的大致形状，下一步是从编写数据协定开始，以定义结果的形状：

```
namespace ProfSharp.Services
    open System
    open System.ServiceModel
    open System.Runtime.Serialization
```

```
[<DataContract>()]
type Forecast() =
    let mutable _city : string = String.Empty
    let mutable _averageExpectedTemperature : double = 0.0
    let mutable _recommendedAttire : string = String.Empty
    let mutable _weather : string = String.Empty
    [<DataMember()>]
    member public f.City
        with get() = _city and set(v) = _city <- v
    [<DataMember>]
    member public f.AverageExpectedTemperature
    with
    get() = _averageExpectedTemperature and
    set(v) = _averageExpectedTemperature <- v
    [<DataMember>]
    member public f.RecommendedAttire
    with get() = _recommendedAttire and set(v) = _recommendedAttire <- v
    [<DataMember>]
    member public f.Weather
    with get() = _weather and set(v) = _weather <- v
```

请注意，这里存在一些在惯用 F# 代码中通常不存在的事物。首先，在 Microsoft WCF 服务世界中，非原始类型（即字符串、int、double 等）需要在数据协定中描述。该类型标记为 [<DataContract>]，每个要通过网络传输的成员都标记有 [<DataMember>] 属性。

还值得注意的是，这些数据协定采用可变类型的形式。之所以需要这样做，主要是为了序列化，因为预计使用该服务的客户端在接收对象时需要使用序列化来重新填充对象。截至撰写本文时，WCF 不会以 F# 认为典型的方式（即你可能用来填充记录的方式）来注水对象，因此，为了允许客户端设置属性，数据协定必须定义可变属性。

数据协定也可以定义为接口，这将允许我们在 F# 侧为数据协定的具体实现构建一个不可变版本。虽然这对 F# 来说稍微更符合惯用法，但对于充当简单 DTO 的对象来说，在这种情况下添加的代码通常不值得麻烦。

当然，仅有 DataContract 并不十分有用。还需要一种检索与 DataContract 匹配的对象或对象的方法。这些是使用服务协定和操作协定定义的：

```
[<ServiceContract>]
type IWeatherService =
[<OperationContract>]
abstract member GetForecastFor: place:string -> Forecast
```

通常，天气服务将实现将字符串转换为与数据协定定义匹配的预报的内容。从表面上看，操作协定非常直接。但是，重要的是要注意，由于 WCF 的工作方式，操作协定中的任何参数都必须命名，否则在托管服务时会引发异常。

当服务协定到位后，下一步是考虑如何满足服务协定的条件。一个好的起点是使用之前可能开发过的任何领域模型。
