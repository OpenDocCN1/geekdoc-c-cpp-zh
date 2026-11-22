

## 辅助库

辅助库可帮助你使用本章讨论的科学库。此处讨论的库可帮助你下载数据、为其使用做准备，并尽可能快地分析数据。

### Requests

数据整理（或清洗）是指将数据从“原始”形式转换为更适合分析的可用格式的过程。这包括检查、纠正、重新映射等过程。你可以使用之前讨论过的 pandas 库完成大量此类工作，但首先你需要获取数据。

鉴于人类知识的大部分都可在线获取，你可能需要一种从万维网上提取数据的方法。请注意，我并非指从在线数据库下载 Excel 电子表格（这很容易），也非指从网页手动复制粘贴文本。我指的是自动提取和处理内容，这一过程称为网页抓取。让我们看看两个开源库来帮助完成此工作：requests 和 Beautiful Soup，以及第三个库 re，它可帮助你清理和纠正数据。

广受信赖的 requests 库旨在使超文本传输协议（HTTP）请求更简单、更人性化。HTTP 是万维网数据通信的基础，其中超文本文档包含指向其他资源的超链接，用户可以例如通过鼠标点击或在网页浏览器中轻触屏幕来轻松访问这些资源。requests 库随 Anaconda 预安装。

让我们看一个示例，在 Jupyter Notebook 中使用 requests 从网站（http://www.analytictech.com/mb021/mlk.htm）抓取马丁·路德·金博士的“我有一个梦想”演讲：

```
import requests

url1 = 'http://www.analytictech.com/mb021/mlk.htm'
page = requests.get(url1)
```

导入 requests 后，你将 URL 地址作为字符串提供。你可以从要提取文本的网站复制并粘贴此地址。requests 库抽象了在 Python 中发出 HTTP 请求的复杂性。get() 方法检索 URL 并将输出分配给 page 变量，该变量引用网页为请求返回的 Response 对象。该对象的 text 属性将网页（包括演讲）作为可读文本字符串保存。

此时，数据采用超文本标记语言（HTML）格式，这是创建网页的标准格式：

```
<!DOCTYPE HTML PUBLIC "-//IETF//DTD HTML//EN">
<html>
<head>
<meta http-equiv="Content-Type"
content="text/html; charset=iso-8859-1">
<meta name="GENERATOR" content="Microsoft FrontPage 4.0">
<title>Martin Luther King Jr.'s 1962 Speech</title>
</head>
<snip>
<p>I am happy to join with you today in what will go down in
history as the greatest demonstration for freedom in the history
of our nation. </p>
--snip--
```

如你所见，HTML 有很多标签，例如 `<head>` 和 `<p>`，用于告知浏览器如何格式化网页。起始标签和结束标签之间的文本称为**元素**。例如，文本 "Martin Luther King Jr.'s 1962 Speech" 是一个标题元素，位于起始标签 `<title>` 和结束标签 `</title>` 之间。段落使用 `<p>` 和 `</p>` 标签进行格式化。
由于这些标签不是原始文本的一部分，在进行任何进一步分析（例如自然语言处理）之前，应将其删除。要删除标签，你需要 Beautiful Soup 库。

### Beautiful Soup

Beautiful Soup 是一个开源 Python 库，用于从 HTML 和 XML 文件中提取可读数据。它随 Anaconda 预安装。

让我们在上一节中 requests 返回的 HTML 文件上使用 Beautiful Soup（简化为 `bs4`）：

```
import bs4
soup = bs4.BeautifulSoup(page.text, 'html.parser')
p_elems = [element.text for element in soup.find_all('p')]
speech = ' '.join(p_elems)
print(speech)
```

导入 bs4 后，我们调用 bs4.BeautifulSoup() 方法并将其传递给包含 HTML 的字符串。soup 变量现在引用一个 BeautifulSoup 对象，这意味着你可以使用 find_all() 方法定位 HTML 文档中段落标签（<p>）之间的演讲。这会生成一个列表，你可以通过将段落元素用空格（' '）连接来将其转换为连续文本字符串。（截断的）结果如下：

```
I am happy to join with you today in what will go down in
history as the greatest demonstration for freedom in the history
of our nation. Five score years ago a great American in whose
symbolic shadow we stand today signed the Emancipation Proclamation.
This momentous decree came as a great beckoning light of hope to
--snip--
```

你现在拥有可以轻松阅读的文本，也可以使用 Python 的众多语言处理工具进行分析。

### 正则表达式

无论你从哪里获取原始数据，它可能包含拼写错误、格式问题、缺失值以及其他阻止你立即使用它的问题。你需要以某种方式对其进行处理，例如重新格式化、替换或删除某些部分，并且你希望批量完成。幸运的是，正则表达式为解析原始文本和执行这些任务提供了各种各样的工具。

正则（或有理）表达式，通常简称为 regex，是一组指定搜索模式的字符。如果你曾在文本编辑器中使用过“查找”或“查找并替换”操作，你可能对这些模式很熟悉。使用模式匹配，regex 帮助你从不想要的文本中隔离并提取想要的文本。

Regex 可以完成那些你通常会交给助手或技术人员的枯燥但重要的工作。例如，它可以扫描与你研究领域相关的文本信息。如果你是一位对地震感兴趣的地震学家，你可以编写程序扫描新闻源中关于这些事件的报道，抓取数据、对其格式化并将其存储在数据库中。

Python 有一个名为 re 的内置模块，你可以使用它来处理正则表达式。让我们看一个示例，你正在文本中搜索 10 位电话号码。在此数据库中，人们以多种方式输入电话号码，例如区号带括号、使用短划线、使用空格等等，但你希望使用 10 个连续数字且不带空格。以下是 re 和 Python 如何帮助你提取和格式化数字：

```
import re

data = "My phone number: (601)437-4455, also my number: (601) 437-4455, \nagain my number: 601-437-4455, still my number: 601.437.4455"

nums = re.findall(r'([\(]?[1-9][0-9] \.\-\)]{10})[0-9]', data)

print(nums)
```

导入 re 并输入数据后，你分配一个名为 nums 的变量并调用 re.findall() 方法。这种语法看起来像某种代码（双关语），就像任何代码一样，你必须知道其诀窍。不深入细节，你基本上是在告诉 findall() 方法以下内容：

- 匹配的文本字符串可能以 ( 符号或数字一到九 [()?[1-9] 开头。
- 中间可以有数字、空格、句点、短划线或括号 [0-9 \.\-\(])]。
- 匹配的字符串必须至少包含 10 个字符 {10}。
- 最后，它必须以零到九之间的数字 [0-9] 结尾。

此次尝试找到了所有输入的数字：

```
['(601)437-4455', '(601) 437-4455', '601-437-4455', '601.437.4455']
```

接下来，你需要使用 re.sub() 方法删除非数字字符，该方法将你提供的字符替换为目标字符。^ 告诉方法查找零到九之间数字以外的所有内容，并将其替换为空，由 '' 表示：

```
nums_nospace = re.sub(r"[^0-9]", "", str(nums))
print(nums_nospace)
```

这会生成一个连续的数字字符串：

```
6014374455601437445560143744556014374455
```

你现在可以使用列表推导式遍历此字符串并提取所需的 10 位数字分组：

```
phone_list = [nums_nospace[x:x+10] for x in range(0, len(nums_nospace), 10)]
print(phone_list)
```

这会生成一个数字列表（作为字符串），格式符合你的要求：

```
['6014374455', '6014374455', '6014374455', '6014374455']
```

这个简单示例既展示了 regex 的强大功能，也体现了其语法令人望而生畏的特性。事实上，regex 可能是 Python 中最不 Pythonic 的东西。幸运的是，由于几乎每个人都在语法方面苦苦挣扎，因此有很多工具、教程、书籍和速查表可供你使用。
你可以在 https://docs.python.org/3/howto/regex.html 和 https://realpython.com/regex-python/ 上找到不错的“操作方法”教程。Al Sweigart 所著的《用 Python 自动化办公：第 2 版》（No Starch Press，2019）第 7 章提供了使用正则表达式进行模式匹配的高级概述，而 Jeffrey Friedl 所著的《精通正则表达式》（O'Reilly，2006）则深入介绍了正则表达式。你可以在许多在线位置找到带有示例的速查表，包括 https://learnexample.github.io/python-regex-cheatsheet/。其他网站，例如 https://regexr.com/ 和 https://www.regexpal.com/，让你可以尝试正则表达式以了解其工作原理。

### Dask

Dask 是一个用 Python 编写的开源并行计算库。它是为扩展 Python 生态系统库（如 pandas、NumPy）

