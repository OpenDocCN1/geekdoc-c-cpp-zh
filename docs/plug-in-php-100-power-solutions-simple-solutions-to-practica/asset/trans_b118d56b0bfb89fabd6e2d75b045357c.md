

## 插件

```javascript
function FrameBust(message)
{
if (top != self)
{
if (message)
{
if (confirm(message))
top.location.replace(self.location.href)
}
else top.location.replace(self.location.href)
}
}
```

## ProtectEmail()

如今，垃圾邮件泛滥成灾，形势比以往任何时候都更加严峻，因为发送垃圾邮件者可以利用庞大的被攻陷计算机僵尸网络，并使用自动化程序不断在网上搜寻可供收集的电子邮件地址。然而，电子邮件仍然至关重要，你通常需要在网站上醒目地显示你的电子邮件地址。

幸运的是，借助此插件，你可以以一种方式显示电子邮件地址，使用户能够点击或复制它，同时它又会对自动电子邮件收集程序进行混淆，如图 11-6 所示，其中的电子邮件地址既可复制又可点击，但实际上并未以完整形式出现在网页中。

### 关于插件

此插件以一种方式混淆电子邮件地址，使得垃圾邮件收集程序不太可能找到它。你可以传入任意数量的参数，因为你需要将电子邮件地址拆分为多个字符串，然后全部作为参数传递。

### 变量、数组和函数

| j | 用于遍历参数数组的局部变量 |
| a | 包含要显示的电子邮件地址的局部变量 |
| arguments | 包含传递给函数的所有参数的数组 |

图 11-6 使用此插件，使你的电子邮件地址可见但不可收集。

![](img/faacab81da20861e0f8059a56e67dfa4_366_0.png)

### 工作原理

这是一个简单的函数，它依赖于这样一个事实：发送给函数的所有参数都可以通过 arguments 数组访问。它所做的是使用 for() 循环将收到的所有参数重新拼接起来，以重建电子邮件地址，如下所示：

```javascript
var a = '';
for (var j=0 ; j < arguments.length ; ++j)
  a += arguments[j]
```

随后，变量 a 用于创建指向电子邮件地址的超链接，代码本身使用分段字符串来进一步混淆内容。然后返回结果，如下所示：

```javascript
return "<a hr" + "ef" + "=\"mai" + "lt" + "o:" + a + "\">" + a + "</a>"
```

### 使用方法

要使用此插件，请将你的电子邮件地址拆分为多个字符串，然后全部传递给插件。以下示例展示了如何为电子邮件地址 simon.jones@myserver.com 执行此操作。

```html
<h2>Please contact me at: <span id="email"></span></h2>
<script>
window.onload = function()
{
  Html('email', ProtectEmail('sim', 'on.j', 'ones',
    '@myserver', 'er.c', 'om'))
}
</script>
```

在希望显示电子邮件地址的位置，只需放置一个空的 span 并为其指定一个 ID。然后，你可以从 JavaScript 代码段中将电子邮件地址插入到 span 的 innerHTML 属性中。如果你确保电子邮件地址被完全拆分为各个部分，那么任何已知的自动收集程序不太可能将其提取出来用于发送垃圾邮件。

### 插件

```javascript
function ProtectEmail()
{
  var a = '';
  for (var j=0 ; j < arguments.length ; ++j)
    a += arguments[j]
  return "<a hr" + "ef" + "=\"mai" + "lt" + "o:" + a + "\">" + a + "</a>"
}
```

## 第 12 章

## 表单与验证

表单验证是你必须在 Web 服务器上执行的操作，以确保接收所需数据，并消除任何试图攻破你的服务器或其中数据的行为。不过，如果你也直接在浏览器中提供验证，对用户来说会非常有帮助。

例如，当用户正在填写表单时提供额外帮助会特别有用，这样如果表单在服务器端验证失败，就无需将其重新呈现给用户。此外，这还能减少带宽使用，并保持服务器上的最佳并发用户数量。

本章包含一些插件，用于为必须填写的空白表单字段提供额外提示；在用户输入的文本量超过预期量时，提供调整文本区域输入大小的功能；检查电子邮件地址和密码是否有效；清理用户输入字符串；以及检查信用卡号码校验和是否有效。

### FieldPrompt()

当表单字段未填写时，会有一大片未被使用的空白区域。借助此插件，你可以在字段中显示一条提示，该提示会在用户开始输入时立即消失。图 12-1 显示了两个使用此插件创建的包含提示的空输入字段，其方式类似于新的 HTML5 placeholder 功能。

### 关于插件

此插件接受一个表单输入对象，如果该对象为空，则显示你选择的提示。它需要以下参数：

- id：对象或对象 ID——不能是数组
- prompt：要显示的提示字符串
- inputcolor：用于显示用户输入的颜色
- promptcolor：显示字体的颜色
- promptstyle：用于提示的字体样式，例如 ‘italic’

![](img/faacab81da20861e0f8059a56e67dfa4_369_0.png)

### 变量、数组和函数

| FP_Empty | 当输入字段不包含任何输入时为 true 的 id 属性，否则为 false |
| value | 包含 id 内容的属性 |
| fontStyle | 包含字段字体样式的 id 样式属性 |
| color | 包含字段文本颜色的 id 样式属性 |
| FP_Off() | 当用户将光标移入字段时调用的子函数 |
| FP_On() | 当用户移出字段时调用的子函数 |

### 工作原理

此插件首先会为输入和提示的颜色及样式设置默认值（如果未传入任何值），如下所示：

```javascript
inputcolor = inputcolor ? inputcolor : '#000000';
promptcolor = promptcolor ? promptcolor : '#888888';
promptstyle = promptstyle ? promptstyle : 'italic';
```

接下来，如果字段为空，则调用 FP_On() 子函数来显示提供的提示，并将 id 的 onfocus 和 onblur 事件分别附加到 FP_Off() 和 FP_On() 子函数，以便根据用户是点击字段内部还是外部来切换提示的显示与隐藏：

```javascript
FP_On() {
O(id).onfocus = FP_Off
O(id).onblur = FP_On
}
```

### FP_Off() 子函数

当字段获得焦点时，会调用此函数。它首先检查 id 的 value 属性，看其是否包含提示字符串。如果包含，则需要移除提示，以便用户输入内容，如下所示：

```javascript
O(id).FP_Empty = true
O(id).value = ''
O(id).fontStyle = ''
O(id).color = inputcolor
```

在此，将 id 的 FP_Empty 属性设置为 true 以指示字段为空，将字段的值设置为空字符串，关闭任何字体样式，并将字段文本颜色设置为 inputcolor 参数的值：

如果字段不包含 prompt 中的值，则将 FP_Empty 属性设置为 false。

### FP_On() 子函数

只要字段中没有用户输入的值，此函数就会显示 prompt 中的值，它通过检查 id 的 value 属性来进行此检查。如果字段包含提示字符串，它还允许执行其中的代码。这样做的原因是，如果用户在显示提示时重新加载页面，则在该函数运行之前，value 属性已经设置为 prompt。以下是插入提示的代码：

```javascript
O(id).FP_Empty = true
O(id).value = prompt
O(id).fontStyle = promptstyle
O(id).color = promptcolor
```

在此，首先将 FP_Empty 属性设置为 true 以指示字段中没有用户输入的文本，将 value 赋值为 prompt 中的字符串，并设置提示的 fontStyle 和 color 属性。

但是，如果 value 属性确实包含用户输入的文本，则将 id 的 FP_Empty 属性设置为 false 以指示这一点。

### 使用方法

要使用此插件，请传递一个表单字段对象、一个提示字符串以及可选的颜色和样式参数。以下示例创建了两个字段，均显示不同的提示：

```html
<h2>Signup Form</h2>
<pre>
Name: <input id='name' type='text' size='50'/>
Email: <input id='email' type='text' size='50'/>
</pre>
<script>
window.onload = function()
{
    FieldPrompt('name', "Please enter your name",
    "#000000", "#444444", 'italic')
    FieldPrompt('email', "Please enter your email address",
    "#000000", "#444444", 'italic')
}
</script>
```

FieldPrompt() 的两次调用也可以使用插件的默认值，如下所示：

```javascript
FieldPrompt('name', "Please enter your name")
FieldPrompt('email', "Please enter your email address")
```

### 插件

```javascript
function FieldPrompt(id, prompt, inputcolor, promptcolor, promptstyle)
{
    inputcolor = inputcolor ? inputcolor : '#000000'
    promptcolor = promptcolor ? promptcolor : '#888888'
    promptstyle = promptstyle ? promptstyle : 'italic'

    FP_On()

    O(id).onfocus = FP_Off
    O(id).onblur = FP_On
