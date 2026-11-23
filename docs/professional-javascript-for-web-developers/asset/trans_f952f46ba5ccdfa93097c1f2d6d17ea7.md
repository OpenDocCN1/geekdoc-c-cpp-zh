

其自身的正确 JSON 表示。实际上，原生 Date 对象具有一个 toJSON() 方法，可自动将 JavaScript Date 对象转换为 ISO 8601 日期字符串（本质上，这与在 Date 对象上调用 toISOString() 相同）。

可以向任何对象添加 toJSON() 方法，例如：

![](img/aa3758c8bb399783ef1ddf650540c2c3_740_0.png)

```
var book = {
    "title": "Professional JavaScript",
    "authors": [
        "Nicholas C. Zakas"
    ],
    edition: 3,
    year: 2011,
    toJSON: function(){
        return this.title;
    }
};
```

```
var jsonText = JSON.stringify(book);
```

JSONStringifyExample05.htm

这段代码在 book 对象上定义了一个 toJSON() 方法，该方法仅返回图书的标题。与 Date 对象类似，此对象会被序列化为一个简单的字符串，而不是对象。你可以从 toJSON() 返回任何序列化值，它都能正常工作。如果返回 undefined，则当对象嵌套在另一个对象中时，该值会变为 null；否则，如果对象是顶级对象，则该值仍为 undefined。

toJSON() 方法可以与过滤器函数一起使用，因此了解序列化过程各部分发生的顺序非常重要。当对象传入 JSON.stringify() 时，会执行以下步骤：

- 1. 如果可用，则调用 toJSON() 方法以检索实际值。否则使用默认序列化。
- 2. 如果提供了第二个参数，则应用过滤器。传入过滤器函数的值将是步骤 1 返回的值。
- 3. 步骤 2 中的每个值都会被适当地序列化。
- 4. 如果提供了第三个参数，则进行适当的格式化。

在决定是创建 toJSON() 方法、使用过滤器函数还是两者都使用时，了解此顺序非常重要。

## 解析选项

JSON.parse() 方法也接受一个额外参数，该参数是一个针对每个键值对调用的函数。此函数称为还原函数（reviver function），用以将其与 JSON.stringify() 接受的替换过滤器函数区分开来，尽管两者的格式完全相同：该函数接收两个参数，即键和值，并需要返回一个值。

如果还原函数返回 undefined，则从结果中删除该键；如果返回任何其他值，则将该值插入结果中。还原函数的一个非常常见的用途是将日期字符串转换为 Date 对象。例如：

![](img/aa3758c8bb399783ef1ddf650540c2c3_741_0.png)

```
var book = {
    "title": "Professional JavaScript",
    "authors": [
        "Nicholas C. Zakas"
    ],
    edition: 3,
    year: 2011,
    releaseDate: new Date(2011, 11, 1)
};

var jsonText = JSON.stringify(book);

var bookCopy = JSON.parse(jsonText, function(key, value) {
    if (key == "releaseDate") {
        return new Date(value);
    } else {
        return value;
    }
});

alert(bookCopy.releaseDate.getFullYear());
```

JSONParseExample02.htm

这段代码首先向 book 对象添加了一个 releaseDate 属性，该属性是一个 Date 对象。对象被序列化以获得有效的 JSON 字符串，然后再解析回一个对象 bookCopy。还原函数会查找 "releaseDate" 键，找到后根据该字符串创建一个新的 Date 对象。得到的 bookCopy.releaseDate 属性随后成为一个 Date 对象，因此可以调用 getFullYear() 方法。

## 摘要

JSON 是一种轻量级数据格式，旨在轻松表示复杂的数据结构。该格式使用 JavaScript 语法的一个子集来表示对象、数组、字符串、数字、布尔值和 null。尽管 XML 可以处理相同的工作，但 JSON 更简洁，并且在 JavaScript 中获得更好的支持。

ECMAScript 5 定义了一个原生 JSON 对象，用于将对象序列化为 JSON 格式以及将 JSON 数据解析为 JavaScript 对象。JSON.stringify() 和 JSON.parse() 方法分别用于这两个操作。这两个方法都有多个选项，允许你更改默认行为以过滤或以其他方式修改该过程。

原生 JSON 对象在各浏览器中得到良好支持，包括 Internet Explorer 8+、Firefox 3.5+、Safari 4+、Opera 10.5 和 Chrome。

## Ajax 和 Comet

### 本章内容

- 使用 XMLHttpRequest 对象
- 处理 XMLHttpRequest 事件
- 跨域 Ajax 限制

2005 年，Jesse James Garrett 撰写了一篇名为“Ajax：一种 Web 应用的新方法”（www.adaptivepath.com/ideas/essays/archives/000385.php）的在线文章。该文章概述了一种他称为 Ajax 的技术，Ajax 是 Asynchronous JavaScript+XML 的缩写。该技术包括在不卸载网页的情况下向服务器请求更多数据，从而带来更好的用户体验。Garrett 解释了如何使用这种技术来改变 Web 自诞生以来一直陷入的传统点击-等待模式。

推动 Ajax 发展的关键技术是 XMLHttpRequest（XHR）对象，该对象最初由 Microsoft 发明，随后被其他浏览器厂商复制。在 XHR 出现之前，Ajax 风格的通信必须通过多种技巧来实现，大多使用隐藏的框架或 iframe。XHR 引入了一个精简的接口，用于向服务器发送请求并评估响应。这使得可以从服务器异步检索更多信息，这意味着用户点击不必刷新页面即可检索更多数据。相反，可以使用 XHR 对象检索数据，然后使用 DOM 将数据插入页面。尽管名称中提到了 XML，但 Ajax 通信与格式无关；该技术关乎在不刷新页面的情况下从服务器检索数据，而不一定是关于 XML。

Garrett 所称的 Ajax 技术实际上已经存在了一段时间。在 Garrett 的文章之前，这种浏览器-服务器通信通常被称为远程脚本，自 1998 年起就可以使用不同的技术实现。早期，可以通过 Java 小程序或 Flash 电影等中介从 JavaScript 发送服务器请求。XHR 对象将原生浏览器通信功能带给开发人员，减少了实现结果所需的工作量。

被重新命名为 Ajax 后，浏览器-服务器通信的普及程度在 2005 年底和 2006 年初急剧上升。对 JavaScript 和 Web 总体的重新关注带来了使用这些功能的新技术和模式。因此，XHR 对象现在是每个 Web 开发人员工具包中必不可少的工具。

### XMLHttpRequest 对象

Internet Explorer 5 是第一个引入 XHR 对象的浏览器。它通过使用 MSXML 库中包含的 ActiveX 对象来实现。因此，浏览器中可能使用三个版本的 XHR 对象：MSXML2.XMLHTTP、MSXML2.XMLHTTP.3.0 和 MSXML2.XMLHTTP.6.0。将 XHR 对象与 MSXML 库一起使用需要一个函数，该函数类似于第 18 章中用于创建 XML 文档的函数，如下例所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_743_0.png)

```javascript
//function for IE versions prior to 7
function createXHR(){
    if (typeof arguments.callee.activeXString == "string"){
        var versions = ["MSXML2.XMLHTTP.6.0", "MSXML2.XMLHTTP.3.0",
            "MSXML2.XMLHTTP"];

        for (var i=0,len=versions.length; i < len; i++){
            try {
                new ActiveXObject(versions[i]);
                arguments.callee.activeXString = versions[i];
                break;
            } catch (ex){
                //skip
            }
        }
    }

    return new ActiveXObject(arguments.callee.activeXString);
}
```

此函数尝试创建 Internet Explorer 上可用的最新版本的 XHR 对象。

Internet Explorer 7+、Firefox、Opera、Chrome 和 Safari 都支持原生 XHR 对象，可以使用 XMLHttpRequest 构造函数按如下方式创建：

```javascript
var xhr = new XMLHttpRequest();
```

如果只需要支持 Internet Explorer 7 及更高版本，则可以放弃前面的函数，改用原生 XHR 实现。另一方面，如果必须将支持扩展到更早版本的 Internet Explorer，则可以扩展 createXHR() 函数以检查原生 XHR 对象，如下所示：

