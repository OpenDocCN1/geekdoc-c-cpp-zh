

## webapi.js 文件中“编辑类别”页面的 JavaScript 和 jQuery

```javascript
var api = "http://localhost:52746/api/categories/";
$(document).ready(function () {
    displayCategories();
    $(document.body).on('click', 'a', function (e) {
        e.preventDefault();
        findCategory($(this).attr("href"));
    });
});
function displayCategories() {
    $.getJSON(api, function (data) {
        var rows = "";
        $.each(data, function (key, val) {
            rows += "<tr><td><a href=" + api + val.CategoryID + ">"
            + val.CategoryID + "</a></td>";
            rows += "<td>" + val.ShortName + "</td>";
            rows += "<td>" + val.LongName + "</td></tr>";
        });
        $('#categories > tbody tr').remove();
        $('#categories > tbody').append(rows);
        clearAll();
    })
    .fail(showError);
}
function findCategory(href) {
    $('#message').html("Finding...");
    $.getJSON(href, function (data) {
        $('#id').val(data.CategoryID);
        $('#id').attr("disabled", "disabled");
        $('#short').val(data.ShortName);
        $('#long').val(data.LongName);
        $('#message').text("");
    })
    .fail(showError);
}
function insertCat() {
    $('#message').text("Inserting...");
    $.ajax({
        type: 'POST',
        url: api,
        data: $('#form1').serialize(),
        dataType: "json",
        success: displayCategories,
        error: showError
    });
} // the updateCat, deleteCat, showError and clearAll functions follow
```

### 描述

- 使用 jQuery 调用 Web API 服务时，Ajax 用于通过异步请求获取和更新数据。这通常被认为是调用 Web API 服务的最佳方式。
- 这再次表明 JavaScript 和 jQuery 对 Web 开发人员的重要性。要了解更多信息，可以使用我们的图书 _Murach's JavaScript_ 和 _Murach's jQuery_。

为 Web 服务，使用 serialize 函数获取表单值，将数据类型设置为 JSON，并设置在成功和出错时调用的函数。

这三个函数为插入、更新或删除操作设置 HTTP 动词，并且它们为 Web 服务使用不同的 URL。插入方法仅使用基 URL，而更新和删除方法将类别 ID 附加到 URL。这样，HTTP 动词、URL 中的数据以及请求正文中的数据将与您在图 24-10 中看到的 Web 服务方法所期望的内容匹配。

这应该能让您了解如何使用 jQuery 调用 Web API 服务。要了解更多信息，请参阅我们的 JavaScript 和 jQuery 图书。

## 使用 C# 代码调用 Web API 服务

正如您刚才所学，您通常希望使用 jQuery 调用 Web API 服务，因为 jQuery 可以从浏览器发出异步 Ajax 请求。但是，您也可以使用 C# 代码同步调用 Web API 服务。例如，在图 24-14 中，您可以看到一个网页，它使用 GridView 控件和 C# 代码隐藏文件来显示 Categories Web 服务返回的类别数据。

当 Web 应用程序调用 Web API 服务时，数据可以作为 JSON 或 XML 数据返回。虽然有用于处理 JSON 的本机和第三方 .NET 类，但 .NET XML 类和 LINQ to XML 功能使 XML 成为使用 C# 代码调用 Web API 服务时的不错选择。

为了说明，此图中的代码使用 System.Net 命名空间的 HttpWebRequest 对象发出 GET 请求。在这里，请求对象的 ContentType 属性指定 XML 作为返回类型。接下来，使用 GetResponse 方法将 Web 服务的响应加载到 WebResponse 对象中，并将该对象中的数据转换为 System.IO 命名空间的 Stream 对象。

一旦 Web 服务响应已序列化到流中，就可以将其读入 System.Data 命名空间的 DataSet 对象中。在此示例中，类别数据将是数据集中的唯一表，因此您将数据集中的第一个表设置为 GridView 的数据源，然后将其绑定到 GridView 控件。顺便说一句，此图中的代码在 Windows 窗体应用程序中也可用。

## 使用 C# 调用 Web API 服务时的类别页面

![](img/5cb033197cf93d63092d2de16fc45438_884_0.png)

### 页面的代码隐藏文件

```csharp
...
using System.Net;
using System.IO;
using System.Data;

public partial class ServerSide : System.Web.UI.Page
{
    protected void Page_Load(object sender, EventArgs e)
    {
        //configure web request object
        string url = "http://localhost:52746/api/categories/";
        HttpWebRequest request = (HttpWebRequest)WebRequest.Create(url);
        request.Method = "GET";
        request.ContentType = "text/xml; encoding='utf-8'";

        //send request, get xml response and convert to stream
        WebResponse response = request.GetResponse();
        Stream stream = response.GetResponseStream();

        //read stream into a dataset
        DataSet ds = new DataSet();
        ds.ReadXml(stream);

        //bind dataset to gridview
        grdCategories.DataSource = ds.Tables[0];
        grdCategories.DataBind();
    }
}
```

### 描述

- 使用 C# 调用 Web API 服务时，会发出常规 HTTP 请求。

## 展望

在本章中，您学习了创建和调用 WCF 服务的基本技能，并了解了 Web API 服务。当然，还有很多东西要学习，从下一章关于 ASP.NET MVC 开始。但是，我们希望本章为您自行深入学习奠定了所需的基础。

## 术语

- Web 服务
- 调用服务
- SOAP（简单对象访问协议）
- 终结点
- REST（表述性状态转移）
- JSON（JavaScript 对象表示法）
- WCF（Windows Communication Foundation）服务
- WCF 服务应用程序
- 操作
- 服务协定接口
- 数据协定类
- 服务协定类
- 代理
- Web API 服务
- 控制器
- 路由框架
- 路由模式
- 操作方法

## 摘要

- Web 服务是驻留在 Web 服务器上的类，可被客户端调用。Web 服务使用 SOAP 或 REST 与客户端通信。
- ASP.NET 4.5 提供两种主要的 Web 服务技术：WCF（Windows Communication Foundation）和 Web API（应用程序编程接口）。WCF 服务通常使用 SOAP，而 Web API 服务始终使用 REST。
- 要创建 WCF 服务，您需要编写一个定义服务操作的服务协定接口。该接口及其属性、方法和事件必须使用正确的特性进行装饰。然后，您需要编写一个实现接口中定义的操作的服务协定类。
- 对于某些 WCF 服务，您还必须编写一个描述服务与客户端之间交换数据的数据协定类。为此，您需要编写一个类，并使用正确的数据特性对其及其属性进行装饰。
- 要从客户端调用 WCF 服务，您首先需要添加服务引用，这将生成一个代理类。然后，您使用代理类进行操作。
- 要创建 Web API 服务，您需要从 Web API 模板创建一个 ASP.NET MVC 应用程序。然后，您需要编写一个包含处理 HTTP 请求的操作方法的控制器。
- 要从客户端调用 Web API 服务，您通常使用 jQuery 方法与服务通信并解析从中返回的 JSON 数据。但您也可以使用 ASP.NET 服务器控件和 C# 来调用该服务。

## ASP.NET MVC 简介

近年来，ASP.NET MVC 作为一种 Web 开发工具越来越受到关注。这是因为它便于单元测试，使用命名和结构约定进行配置，并直接处理 HTTP 请求。有时，您甚至会看到 ASP.NET MVC 被宣传为 ASP.NET Web Forms 的替代品，但事实并非如此。

相反，您应该将 ASP.NET MVC 视为 Web Forms 的补充，因为两者各有优势。Web Forms 通常用于内联网 Web 应用程序以及需要使用状态或复杂服务器控件的网站。MVC 通常用于高流量且需要搜索引擎优化和良好性能的网站。

在本章中，您将学习使用 ASP.NET MVC Web 应用程序的基本概念和技能。然后，您可以决定是否想深入了解 ASP.NET MVC。

- **MVC 简介** ........................866
- MVC 设计模式....................................866
- 购物车作为 MVC 应用程序................868
- **ASP.NET MVC 简介 ....................870**
- 如何启动 ASP.NET MVC 应用程序..............870
- 新 MVC 应用程序的文件夹和文件......872
- Razor 视图引擎和语法......................874
- 如何使用路由..................................874
- 如何创建模型......................................876
- 如何创建控制器................................878
- 如何创建视图.......................................880
- **如何使用视图 ................................882**
- 如何使用布局视图 ........................882
- 如何使用常规视图........................884
- 如何使用强类型视图................886
- **如何使用控件和回发 ...........888**
- 如何使用控件 ................................888
- 如何使用重定向............................890
- 如何使用 jQuery 添加 AutoPostBack 功能...892
- 如何使用 FormCollection 对象 .........892
- 如何使用模型绑定..........................894
- 展望 ................................................896

