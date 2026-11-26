

本文档中的 <h1> 标签定义了标识符为 head1 和 head2 的标题。<form> 部分定义了一个包含两个复选框的表单，每个标题对应一个。当复选框被修改时，会使用 onClick 方法来调用 ShowHide() 函数。

该函数在文档头部的 <script> 语句内定义。该函数使用 getElementById() 方法将 head1 和 head2 变量分配给标题对象。接着，它将 showhead1 和 showhead2 变量分配给复选框的内容。最后，该函数使用 style.visibility 属性来设置标题的可见性。

图 15.7 展示了此示例的实际效果。在图中，第二个标题的复选框已被取消选中，因此只有第一个标题可见。

### 提示

设置 visibility 属性的代码行可能看起来有点奇怪。? 和 : 字符创建条件表达式，这是处理 if 语句的简写方式。要复习条件表达式，请参见第 18 章“使用条件和循环控制流程”。

![](img/dc3540d1870e97001a88e6a215b15714_325_0.png)

图 15.7
文本隐藏/显示示例的实际效果。

## 修改页面中的文本

接下来，你可以创建一个简单的脚本来修改网页中标题的内容。如前面在本章中所学，文本节点的 nodeValue 属性包含其实际文本，而标题的文本节点是该标题的子节点。因此，更改标识符为 head1 的标题文本的语法如下：

```
var head1 = document.getElementById('head1');
head1.firstChild.nodeValue = 'New Text Here';
```

这将变量 head1 分配给标题的对象。firstChild 属性返回作为标题唯一子节点的文本节点，其 nodeValue 属性包含标题文本。

使用此技术，可以轻松创建一个允许动态更改标题的页面。清单 15.7 显示了此脚本的完整 HTML 文档。

## 清单 15.7 完整的文本修改示例

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
    "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">

<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
    <title>Dynamic Text in JavaScript</title>
    <script type="text/javascript">
    function ChangeTitle() {
        if (!document.getElementById) return;
        var newtitle = document.form1.newtitle.value;
        var head1 = document.getElementById("head1");
        head1.firstChild.nodeValue=newtitle;
    }
    </script>
</head>
<body>
<h1 id="head1">Dynamic Text in JavaScript</h1>
<p>Using the W3C DOM, you can dynamically change the
heading at the top of this page. Enter a new title and
click the Change! button.</p>
<form action="" name="form1">
<input type="text" name="newtitle" size="40" />
<input type="button" value="Change!" onclick="ChangeTitle();" />
</div>
</form>
</body>
</html>
```

此示例定义了一个表单，使用户可以为本页面输入新标题。按下按钮会调用在文档头部中定义的 ChangeTitle() 函数。该函数获取用户在表单中输入的值，并将标题的值更改为新文本。

图 15.8 展示了在输入新标题并单击 Change! 按钮后，本页面的实际效果。

![](img/dc3540d1870e97001a88e6a215b15714_327_0.png)

图 15.8 标题修改示例的实际效果。

## 向页面添加文本

接下来，你可以创建一个实际向页面添加文本的脚本。为此，你必须先创建一个新文本节点。此语句创建一个带有文本“this is a test”的新文本节点：

```
var node=document.createTextNode("this is a test");
```

接下来，你可以将此节点添加到文档中。为此，你使用 appendChild() 方法。文本可以添加到任何可包含文本的元素中，但我们将使用段落。以下语句添加文本节点 document.getElementById("p1").appendChild(node);

## 清单 15.8 向页面添加文本

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
    "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Adding Text to a Page</title>
```

## 清单 15.8 续

```
<script type="text/javascript">
function AddText() {
    if (!document.getElementById) return;
    var sentence=document.form1.sentence.value;
    var node=document.createTextNode(" " + sentence);
    document.getElementById("p1").appendChild(node);
    document.form1.sentence.value="";
}
</script>
</head>
<body>
<h1 id="p1">Create Your Own Content!</h1>
<p id="p1">Using the W3C DOM, you can dynamically add
sentences to this paragraph. Type a sentence and click
the Add Button.</p>
<form action="" name="form1">
<div>
<input type="text" name="sentence" size="65" />
<input type="button" value="Add!" onclick="AddText();" />
</div>
</form>
</body>
</html>
```

在此示例中，<p> 部分定义将保存添加文本的段落。<form> 部分定义了一个带有名为 sentence 的文本字段和一个 Add 按钮的表单，该按钮会调用 AddText() 函数。此函数在文档头部中定义。

AddText() 函数首先将 sentence 变量分配给在文本字段中输入的文本。接着，它创建一个包含该句子的新文本节点，并将新文本节点追加到段落中。

将此文档加载到浏览器中进行测试，尝试通过输入句子并单击 Add 按钮来添加多个句子。图 15.9 显示了在向段落中添加多个句子后的此文档。

![](img/dc3540d1870e97001a88e6a215b15714_329_0.png)

图 15.9 文本添加示例的实际效果。

## 总结

在本章中，你了解了 DOM（JavaScript 的网页对象层次结构）。你学习了如何使用 document 对象来处理文档，并使用 history 和 location 对象来控制浏览器中显示的当前 URL。

此外，你学习了可用于管理 DOM 对象的函数和属性，并使用示例脚本来隐藏和显示页面中的元素、修改文本以及添加文本。你还学习了如何使用 HTML 和 CSS 定义可定位的层，以及如何使用 JavaScript 动态使用定位属性。

对 DOM 的这些基础知识让你有能力（此处无双关语）以更高级的方式使用 JavaScript，正如你在接下来的章节中将学到的那样。

## 问答

Q. 我可以避免为想要通过脚本处理的每个 DOM 对象分配 id 属性吗？
A. 可以。尽管本章中的脚本通常出于方便起见使用 id 属性，但你实际上可以通过 firstChild 和 nextSibling 等节点属性的组合来定位页面中的任何对象。不过，请记住，对 HTML 所做的任何更改都可能更改元素在 DOM 层次结构中的位置，因此 id 属性是处理此问题的可靠推荐方式。

Q. 我可以使用 history 和 document 而不是 window.history 和 window.document。在其他情况下，我可以省略 window 对象吗？
A. 可以。例如，你可以使用 alert 而不是 window.alert 来显示消息。window 对象包含当前脚本，因此被视为默认对象。但是，请注意，在使用框架、层、多个窗口或事件处理程序时，不应省略 window 对象的名称。

Q. 我可以更改历史记录条目或阻止用户使用“后退”和“前进”按钮吗？
A. 你无法更改历史记录条目。你无法阻止使用“后退”和“前进”按钮，但可以使用 location.replace() 方法加载一系列不会出现在历史记录中的页面。有一些技巧可以阻止“后退”按钮正常工作，但我不推荐使用它们——那种做法会给 JavaScript 带来坏名声。

Q. 当我的网页包含多个 HTML 文档时会发生什么情况，例如使用框架时？
A. 在这种情况下，每个窗口或框架都有自己的 document 对象，用于存储其包含的 HTML 文档的元素。

Q. 如果 DOM 允许动态更改任何对象，为什么定位示例需要使用 <div> 标签来定义层？
A. 该示例同样可以轻松移动标题或段落。<div> 只是一种方便且标准的方式，用于对对象进行分组并创建带有边框的方形对象。

