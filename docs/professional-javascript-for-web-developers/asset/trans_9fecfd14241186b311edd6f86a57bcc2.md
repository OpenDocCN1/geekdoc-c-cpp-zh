

```javascript
alert (xmldom.documentElement.firstChild.tagName); // "child"
var anotherChild = xmldom.createElement("child");
xmldom.documentElement.appendChild(anotherChild);
var children = xmldom.getElementsByTagName("child");
alert(children.length); //2
```

一旦DOM文档中填充了XML内容，它就可以像任何其他DOM文档一样进行交互，包括所有方法和属性。

解析错误由parseError属性表示，这是一个包含多个与解析问题相关的属性的对象。这些属性如下：

- errorCode — 指示所发生错误类型的数字代码，若无错误则为0。
- filePos — 发生错误的文件位置。
- line — 发生错误的行号。
- linepos — 发生错误的行上的字符位置。
- reason — 对错误的纯文本说明。
- srcText — 导致错误的代码。
- url — 导致错误的文件的URL（如果可用）。

parseError的valueOf()方法返回errorCode的值，因此您可以使用以下代码检查是否发生了解析错误：

```javascript
if (xmldom.parseError != 0) {
    alert("Parsing error occurred.");
}
```

错误代码可能是正数或负数，因此您只需检查它是否不等于0。解析错误的详细信息易于访问，可用于指示更有用的错误信息，如以下示例所示：

```javascript
if (xmldom.parseError != 0) {
    alert("An error occurred:\n"
    + xmldom.parseError.errorCode + "\n"
    + "Line: " + xmldom.parseError.line + "\n"
    + "Line Pos: " + xmldom.parseError.linepos + "\n"
    + "Reason: " + xmldom.parseError.reason);
}
```

您应在调用loadXML()后立即检查解析错误，然后再尝试查询XML文档以获取更多信息。

## XML序列化

XML序列化已内置于Internet Explorer的DOM文档中。每个节点都有一个xml属性，可用于检索表示该节点的XML字符串，如本示例所示：

```javascript
alert(xmldom.xml);
```

这种简单的序列化方法可用于文档中的每个节点，允许您序列化整个文档或特定子树。

## 加载XML文件

Internet Explorer的XML文档对象也可以从服务器加载文件。与DOM Level 3功能一样，XML文档必须位于运行JavaScript代码的页面所在的同一服务器上。也与DOM Level 3类似，文档可以同步或异步加载。要确定使用哪种方法，请将async属性设置为true或false（默认值为true）。示例如下：

```javascript
var xmldom = createDocument();
xmldom.async = false;
```

一旦确定了加载XML文档的模式，对load()的调用将启动下载过程。该方法接受一个参数，即要加载的XML文件的URL。在同步模式下运行时，对load()的调用后可立即检查解析错误和其他XML处理，如下所示：

![](img/aa3758c8bb399783ef1ddf650540c2c3_688_0.png)

```javascript
var xmldom = createDocument();
xmldom.async = false;
xmldom.load("example.xml");

if (xmldom.parseError != 0){
    //handle error
} else {
    alert(xmldom.documentElement.tagName); //"root"
    alert(xmldom.documentElement.firstChild.tagName); //"child"

    var anotherChild = xmldom.createElement("child");
    xmldom.documentElement.appendChild(anotherChild);

    var children = xmldom.getElementsByTagName("child");
    alert(children.length); //2

    alert(xmldom.xml);
}
```

由于XML文件是同步处理的，代码执行将停止直到解析完成，从而允许简单的编码过程。虽然这可能很方便，但如果下载时间比预期长，也可能导致长时间延迟。通常会异步加载XML文档以避免此类问题。

当异步加载XML文件时，需要将onreadystatechange事件处理程序分配给XML DOM文档。有四种不同的就绪状态：

- 1 — DOM正在加载数据。
- 2 — DOM已完成加载数据。
- 3 — DOM可以使用，尽管某些部分可能不可用。
- 4 — DOM已完全加载并准备好使用。

从实际角度来看，唯一值得关注的就绪状态是4，它表示XML文件已完全下载并解析为DOM。您可以通过readyState属性检索XML文档的就绪状态。异步加载XML文件通常使用以下模式：

![](img/aa3758c8bb399783ef1ddf650540c2c3_689_0.png)

```javascript
var xmldom = createDocument();
xmldom.async = true;
xmldom.onreadystatechange = function(){
    if (xmldom.readyState == 4){
        if (xmldom.parseError != 0){
            alert("An error occurred:\nError Code: "
                + xmldom.parseError.errorCode + "\n"
                + "line: " + xmldom.parseError.line + "\n"
                + "line Pos: " + xmldom.parseError.linepos + "\n"
                + "Reason: " + xmldom.parseError.reason);
        } else {
            alert(xmldom.documentElement.tagName); //"root"
            alert(xmldom.documentElement.firstChild.tagName); //"child"
            var anotherChild = xmldom.createElement("child");
            xmldom.documentElement.appendChild(anotherChild);
            var children = xmldom.getElementsByTagName("child");
            alert(children.length); //2
            alert(xmldom.xml);
        }
    }
};
xmldom.load("example.xml");
```

请注意，onreadystatechange事件处理程序的分配必须在调用load()之前进行，以确保其能及时被调用。还请注意，在此事件处理程序内，必须使用XML文档变量的名称xmldom，而非this对象。ActiveX控件出于安全考虑不允许使用this。一旦文档的就绪状态达到4，即可安全地检查是否存在解析错误并开始XML处理。

> 虽然可以通过XML DOM文档对象加载XML文件，但通常建议改用XMLHttpRequest。XMLHttpRequest对象以及Ajax通常将在第21章中讨论。

## 跨浏览器XML处理

由于很少有开发人员有幸只为单一浏览器开发，因此经常需要为XML处理创建浏览器一致化函数。对于XML解析，以下函数适用于所有主要浏览器：

```javascript
function parseXml(xml){
    var xmldom = null;
    if (typeof DOMParser != "undefined"){
        xmldom = (new DOMParser()).parseFromString(xml, "text/xml");
        var errors = xmldom.getElementsByTagName("parsererror");
        if (errors.length){
            throw new Error("XML parsing error: " + errors[0].textContent);
        }
    } else if (typeof ActiveXObject != "undefined"){
        xmldom = createDocument();
        xmldom.loadXML(xml);
        if (xmldom.parseError != 0){
            throw new Error("XML parsing error: " + xmldom.parseError.reason);
        }
    } else {
        throw new Error("No XML parser available.");
    }
    return xmldom;
}
```

CrossBrowserXmlExample01.htm

parseXml()函数接受一个参数，即要解析的XML字符串，然后使用功能检测来确定使用哪种XML解析模式。由于DOMParser类型是最广泛可用的解决方案，函数首先会测试其是否可用。如果可用，则会创建一个新的DOMParser对象，并将XML字符串解析到xmldom变量中。由于DOMParser不会在Internet Explorer 9+以外的浏览器中为解析错误抛出错误，因此会检查返回的文档是否存在错误，如果发现错误，则会抛出带有消息的错误。

函数的最后一部分检查ActiveX支持，并使用先前定义的createDocument()函数以正确签名创建XML文档。与DOMParser一样，结果会被检查解析错误。如果发现错误，则会抛出指示所报告描述的错误。

