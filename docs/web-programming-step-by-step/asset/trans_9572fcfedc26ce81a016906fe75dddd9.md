

## 处理错误

另外两个常见的处理事件是 onFailure 和 onException 事件。如果请求出现问题，了解这一点非常重要，以便我们可以纠正问题。示例 12.13 展示了带有错误处理程序的前一个程序的修改版本，以及请求失败时会出现的窗口截图。

处理错误的函数接受一个可选的第二个参数，表示发生的任何异常。我们使用异常对象的 message 属性来显示发生错误的相关信息。如果 Ajax 代码中存在某种语法错误，也会发生 onException 事件，因此设置事件处理程序以告知是否出错非常重要；否则，调试编写不良的 Ajax 请求几乎是不可能的。本教材不详细讨论 JavaScript 异常，但如果您对该主题感兴趣，请参阅本章的参考文献部分。

```
// called when the Display Transcript Async button is clicked
function displayTranscriptClickAsync3() {
  new Ajax.Request(
    "ajax_files/transcript.txt",
    {
      method: "get",
      onSuccess: ajaxCompleted,
      onFailure: ajaxFailed,
      onException: ajaxFailed
    }
  );
}

function ajaxCompleted(ajax) {
  // ...
}

function ajaxFailed(ajax, exception) {
  var msg = "Error making Ajax request:\n\n";
  if (exception) {
    msg += "Exception: " + exception.message;
  } else {
    msg += "Server status:\n" + ajax.status + " " + ajax.statusText +
      "\n\nServer response text:\n" + ajax.responseText;
  }
  alert(msg);
}
```

### 示例 12.13 带有错误处理的 Prototype Ajax 请求

![](img/b9238616310716971170a44e5b96fc70_472_0.png)

### 带有错误处理的 Prototype Ajax 请求（输出）

在大多数页面中，您可能不会弹出错误消息，而是会使用 DOM 将其注入页面中的某个元素。我们鼓励您使用 ajaxFailed 函数作为模板，提供更用户友好的错误处理。

## Ajax.Updater

在 Ajax 编程中，一种常见的模式是从服务器获取文本或 HTML 数据，然后将该数据直接放入页面中的某个元素。为了方便此操作，Prototype 提供了一个名为 Ajax.Updater 的对象。该对象的构造函数接受三个参数：一个表示页面元素 id 的字符串，一个表示要获取的 URL 的字符串，以及花括号中的一组其他选项（后两个参数与 Ajax.Request 对象的前两个参数相同）。其一般语法如示例 12.14 所示。

```
new Ajax.Updater(
  "id",
  "url",
  {
    option: value,
    option: value,
    ...
    option: value
  }
);
```

### 示例 12.14 Ajax.Updater 的语法模板

例如，本章中我们的第一个同步 Ajax 代码示例从名为 notes.txt 的文件获取文本，并将其直接放入 id 为 output 的元素中。要使用 Ajax.Updater 做同一件事，您将编写示例 12.15 中所示的代码。

```
function loadClick() {
    new Ajax.Updater(
        "output",
        "ajax_files/notes.txt",
        {
            method: "get"
        }
    );
}
```

### 示例 12.15 使用 Ajax.Updater

Prototype 还有其他一些有用的 Ajax 功能，我们不会详细讨论。例如，表单的 DOM 对象有一个名为 request 的强大方法，可以在一次调用中使用 Ajax 自动提交表单。还有一个名为 serialize 的方法，它将表单中的所有查询参数和值打包并作为字符串返回。

Prototype 提供了一些其他有用的 Ajax 对象。其中之一是 Ajax.PeriodicalUpdater，它类似于 Ajax.Updater，但通过按给定间隔获取 URL 的数据来反复更新元素的内容。当您想要轮询服务器以获取最新数据时，这很有用。另一个是 Ajax.Responders，它允许您创建通用处理程序来处理整个页面上任何 Ajax 请求的事件。本教材不详细讨论这些对象，但 Prototype 的网站提供了文档和示例。

## 12.2.5 Ajax 安全性与调试

> 安全注意事项
> Ajax 代码只能连接到当前页面的 Web 服务器。

Ajax 的能力是有限的。Ajax 代码只能从托管页面的同一 Web 服务器获取文件。这可能会令人沮丧，因为这意味着您无法从硬盘可靠地测试 Ajax 代码。您需要将其上传到 Web 上才能使其工作。

此限制之所以存在是有充分理由的。如果 Ajax 代码可以连接到任意网站，恶意网站就很容易窃取个人信息并在您的浏览器中造成混乱。这些限制有助于保护 Web 免受攻击。

如果您尝试连接到不允许的 URL，您的代码将引发异常。如果您使用的是 Prototype，其 Ajax.Request 对象将触发 onException 事件，您可以选择处理它。Firebug 中的异常对象如图 12.4 所示。

![](img/b9238616310716971170a44e5b96fc70_473_0.png)

### 图 12.4 Firebug 中的 Ajax 异常

Ajax 还为调试带来了一些独特的问题。代码中的一个小错误可能导致页面上没有任何变化，或者页面上出现未定义的值。很难判断您是否甚至从 Web 服务器请求了任何数据，如果请求了，返回了什么数据。

Firebug 有一个 Net 选项卡，显示浏览器为您的页面发起的所有 HTTP 请求。检查此选项卡可以告诉您 Ajax HTTP 请求是否已发送。如果没有，您应该仔细检查构建请求对象的那一行是否有错误。如果请求确实已发送，您可以单击其旁边的 [+] 来检查其 URI、随其发送的任何参数以及返回的确切响应。图 12.5 显示了 Firebug Net 选项卡的外观。

![](img/b9238616310716971170a44e5b96fc70_474_0.png)

### 图 12.5 Firebug Net 选项卡

如果您的请求不起作用，请检查请求 URL，以确保它是您预期的 URL。您还可以通过将其复制/粘贴到新窗口或选项卡中的浏览器地址栏来测试此 URL，以查看是否可以在浏览器中正常获取数据。如果 URL 没问题，请查看 Response 子选项卡，看看服务器返回了什么数据。是您预期的数据吗？如果是，问题出在处理该数据的代码中，您可以回退到传统的 JavaScript 调试技术来找出问题所在。

## 自我检查

- 5. XMLHttpRequest 对象有几个重要属性。以下每个属性如何使用：onreadystatechange、readyState 和 status？
- 6. 您的 JavaScript 代码如何知道 Ajax 请求的结果何时到达？（答案是否取决于您执行的是同步请求还是异步请求？）如何访问从 Web 服务器检索到的文本数据？
- 7. Prototype 以哪些方式使 Ajax 编程更加容易？
- 8. 使用 Prototype 创建 Ajax 请求时，如何指定请求是 HTTP GET 还是 POST？
- 9. Prototype 的 Ajax.Request 和 Ajax.Updater 之间有什么区别？何时适合使用每个？
- 10. Ajax 代码受到哪些安全限制，Ajax 为何设计了这些安全限制？如何检测您的程序何时违反了此类限制？

## 12.3 XML

到目前为止，我们已通过使用 XMLHttpRequest 对象（以及 Prototype AJAX 封装器）异步连接网站与动态数据，完成了 Ajax 过程的前三个步骤。但请求的用处取决于它获取的数据。我们在之前的示例中获取的数据是纯文本，但 Web 上的许多有用数据采用其他格式。在本节中，我们将讨论一种非常广泛使用的数据格式，称为 XML，以及如何在 Ajax 代码中解析 XML 数据，从而完成 Ajax 过程。

### 12.3.1 什么是 XML？

历史上，大量数据以纯文本形式存储，使用空格、换行符和各种其他字符来分隔数据片段。例如，示例 12.16 中的数据可能表示聊天消息日志，其中时间后跟一个 |，后跟用户名，后跟另一个 |，后跟消息。

```
1:57 | Jessica Miller | So do we have a title yet?
1:58 | Marty Stepp | I was hoping we'd use one that is a pun on my name?
2:03 | Jessica Miller | sheesh
...
```

### 示例 12.16 作为格式化文本的聊天记录

要处理或重新组织文本聊天数据，首先需要按 \n 换行符拆分字符串，然后按 | 拆分每一行，等等；真是麻烦。此外，这里没有标准化；我们只是编造了上述格式，不太可能有其他软件使用相同的格式。因此，您不太可能找到任何现成的工具来帮助您拆分和处理数据。

XML 是一种更正式的存储结构化文本数据的方式，旨在标准化数据存储方式并摆脱上述这种拼凑的格式。在许多情况下，XML 数据比纯文本更易于处理。XML 是一种用于创建标记以存储层次数据的规范。XML 描述了一种基于标记的文本标记语法，但不描述应该或不应该使用哪些标记。可以通过创建一组标记、属性，并决定哪些标记应嵌套在其他标记内等，来创建基于 XML 的格式。

可以将 XML 视为 HTML，但没有关于哪些标记是合法的预定义规则。XML 语法看起来很像 HTML 语法，带有 < 和 > 中的标记，但 XML 旨在存储数据，而不仅仅是表示网页。您不是拥有一组固定的标记可用，而是可以编造有助于最佳组织数据的标记。之前的消息数据，转换为 XML 后，可能具有示例 12.17 所示的外观。

```
<?xml version="1.0" encoding="UTF-8"?>
<messages>
<message time="1:57" sender="Jessica Miller">
So do we have a title for the book yet?
</message>
<message time="1:58" sender="Marty Stepp">
I was hoping we'd use one that is a pun on my name?
</message>
<message time="2:03" sender="Jessica Miller">sheesh</message>
</messages>
```

### 示例 12.17 作为 XML 的聊天记录

