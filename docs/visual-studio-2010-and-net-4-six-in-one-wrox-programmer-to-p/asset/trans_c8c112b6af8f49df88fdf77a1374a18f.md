

或者，你可以获取文档中的第一个 li 元素：

![](img/82380937858cf194794c233587bd3c1e_895_0.png)

```
Sys.get('li')
```

代码文件 [3.AjaxLibrary\02-Selector.htm] 可在 Wrox.com 下载

你还可以使用 context 参数来限定搜索范围，并获取父元素中 ID 为“continents”的第一个元素：

![](img/82380937858cf194794c233587bd3c1e_895_1.png)

```
Sys.get('li', Sys.get('#continents'))
```

代码文件 [3.AjaxLibrary\02-Selector.htm] 可在 Wrox.com 下载

如你可能已经注意到，该方法始终只返回单个元素（第一个匹配项），而不返回元素集。另一个需要注意的是，不同类型的搜索（按组件名称、按 ID、按类或按元素名称）不会组合到单个选择器中。这两点看起来都是 Sys.get 方法非常严格的限制，尤其是当你熟悉 jQuery 库的功能时。好消息是，如果 jQuery 库已加载到页面中，且选择器不属于之前提到的任何格式，则调用会自动转发给 jQuery。这意味着你不需要知道是由 Microsoft Ajax 库还是 jQuery 库解析查询；你只需使用任何想要的语法，然后处理结果即可。

延续之前的示例，如果你有 jQuery，则可以使用 Sys.get 不仅获取第一个内容，还可以获取最后一个内容：

![](img/82380937858cf194794c233587bd3c1e_895_2.png)

```
Sys.get('#continents .item:last')
```

代码文件 [3.AjaxLibrary\02-Selector.htm] 可在 Wrox.com 下载

你也可以获取第四个大洲：

![](img/82380937858cf194794c233587bd3c1e_895_3.png)

```
Sys.get('#continents .item:eq(3)')
```

代码文件 [3.AjaxLibrary\02-Selector.htm] 可在 Wrox.com 下载

你甚至可以获取第一个“美洲”大洲：

![](img/82380937858cf194794c233587bd3c1e_895_4.png)

```
Sys.get('#continents .item:contains("America")')
```

代码文件 [3.AjaxLibrary\02-Selector.htm] 可在 Wrox.com 下载

如你所见，jQuery 与 Microsoft Ajax 库集成得非常好。因此，你可以在应用程序中同时使用两者的优势。

## 脚本加载器

本章前面，你了解了 Microsoft 如何拆分 ScriptManager 加载的 JavaScript 文件，以优化页面加载时间。如果你在浏览器中使用 Microsoft Ajax 库且服务器上不使用 ASP.NET Ajax，则这些拆分的脚本文件也可用于纯客户端代码。但是，在这种情况下，你有责任确保在使用所需文件之前加载所有文件，并且它们按正确顺序加载。这时，新的脚本加载器可以让你的生活更轻松。

因为 Microsoft Ajax 库由 JavaScript 文件组成，将其纳入网页的自然方式是在页面头部中使用声明式 script 标签：

```
<script type="text/javascript" src="MicrosoftAjax.js"></script>
```

但是，JavaScript 允许你使用命令式代码下载外部脚本文件，而 Microsoft Ajax 库的脚本加载器封装了此功能并添加了其他功能。脚本加载器实现在 Sys.Loader 类型中，该类型位于非常小（11 KB）的 Start.js 文件中。Start.js 文件旨在作为整个库的引导程序，也是你在 script 标签中必须引用的唯一脚本文件。由于 Microsoft Ajax 库可通过 Microsoft Ajax CDN 获得，你也可以从那里加载它：

```
<script src="http://ajax.microsoft.com/ajax/beta/0911/Start.js" type="text/javascript"></script>
```

在客户端下载并解析 Start.js 文件后，你可以使用 Sys.require 方法定义代码依赖的标准脚本文件。例如，如果你需要历史和 jQuery 支持，可以这样加载它们：

```
<script src="Start.js" type="text/javascript"></script>
<script type="text/javascript">
Sys.require(
    [Sys.scripts.History, Sys.scripts.jQuery],
    function()
    {
    } // History and jQuery available here
);
</script>
```

Sys.require 方法接受三个参数，但在大多数情况下，你可能只会使用两个参数。在第一个参数中，你可以定义应加载的功能。表 19-1 显示了可用的拆分脚本文件功能，你可以使用 Sys.scripts（类似于枚举）值来引用它们。

## 表 19-1：可用的拆分脚本文件

| 脚本文件名 | SYS.SCRIPTS 值 |
|---|---|
| MicrosoftAjaxAdoNet.js | AdoNet |
| MicrosoftAjaxApplicationServices.js | ApplicationServices |
| MicrosoftAjaxComponentModel.js | ComponentModel |
| MicrosoftAjaxCore.js | Core |
| MicrosoftAjaxDataContext.js | DataContext |
| MicrosoftAjaxGlobalization.js | Globalization |
| MicrosoftAjaxHistory.js | History |
| MicrosoftAjaxNetwork.js | Network |
| MicrosoftAjaxSerialization.js | Serialization |
| MicrosoftAjaxTemplates.js | Templates |
| MicrosoftAjaxWebServices.js | WebServices |
| jquery-1.3.2.min.js | jQuery |
| jquery.validate.min.js | jQueryValidate |

功能还可以包含 *组件*。例如，如果你在页面上使用 DataView 和 Watermark 组件，则不需要知道哪些脚本文件包含它们。你只需通过单个 Sys.require 调用加载它们：

```
Sys.require([Sys.components.dataView, Sys.components.watermark]);
```

由于 Sys.require 函数异步加载脚本，你可能会发现第二个参数很有用，它是一个回调，在所有功能可用时调用。

脚本加载器依赖于通过 Start.js 文件中的 Sys.loader.defineScripts 方法定义的每个功能的元数据。由于你也可以使用此方法来描述自定义脚本文件，因此值得看看 Microsoft 是如何做的（来自 Start.js 的代码片段）：

```
loader.defineScripts
{
    releaseUrl: "*/MicrosoftAjax" + "(0).js",
    debugUrl: "*/MicrosoftAjax" + "(0).debug.js",
    executionDependencies: ["Core"]
},
{
    name: "Core",
    executionDependencies: null,
    isLoaded: !!window.Type
},
{
    name: "Serialization",
    isLoaded: !!Sys.Serialization
},
{
    name: "Network",
    executionDependencies: ["Serialization"],
    isLoaded: !!(Sys.Net && Sys.Net.WebRequest)
},
{
    name: "WebServices",
    executionDependencies: ["Network"],
    isLoaded: !!(Sys.Net && Sys.Net.WebServiceProxy)
}
// Additional lines omitted for clarity [...]
}
];
```

如你所见，元数据描述不遵循面向对象方法。相反，它使用 JavaScript 字面量来最大限度减少所需代码。函数的第二个参数包含用于定义自定义元数据的脚本集，第一个参数包含应用于每个定义脚本的默认属性集。

对于每个脚本，你可以设置以下属性：

- 用于标识脚本的唯一名称。名称会自动作为别名添加到 `Sys.scripts` 集合中，你可以使用它来引用脚本。
- `releaseUrl` 和 `debugUrl`，分别指向文件的压缩版和详细版。加载器会根据其自身的 URL（`start.js` 或 `start.debug.js`）以及 `Sys.debug` 属性自动使用正确的版本。此外，如果你从 Microsoft Ajax CDN 加载 `Start.js` 文件，则后续文件也将从 CDN 而不是你的服务器下载——但 jQuery 和 jQuery Validate 除外，它们始终从 CDN 下载。`%` 标记将被 `Sys.loader.basePath` 属性的值替换，`(0)` 标记将被脚本名称替换。
- 布尔表达式（在 `isLoaded` 属性中）可用于测试脚本是否已成功加载。
- 应在当前脚本加载之前（dependencies 属性）或在当前脚本执行之前（`executionDependencies` 属性）加载的其他脚本列表。
- 脚本文件中内置的其他脚本列表（在 `contains` 属性中）。这仅由复合脚本使用。
- 脚本中实现的插件、组件和行为。

请注意 `executionDependencies` 属性，因为这赋予了加载器真正的威力。由于加载器拥有脚本依赖项的信息，你不再需要担心它们！你只需引用一个功能，就可以确保在想要使用它时，所有所需的脚本文件都已加载。

