

此函数仅从当前对象（this）读取属性，在每个属性前打印一个标签字符串，然后换行。

你现在有了一个打印名片的函数，但它尚未正式成为 Card 对象的方法。你需要做的最后一件事是将 printCard 纳入 Card 对象的函数定义中。以下是修改后的函数定义：

```
function Card(name,email,address,phone) {
  this.name = name;
  this.email = email;
  this.address = address;
  this.phone = phone;
  this.printCard = printCard;
}
```

添加的语句看起来就像另一个属性定义，但它引用的是 printCard 函数。只要 printCard 在脚本的其他地方有自己的函数定义，这个新方法就能正常工作。方法本质上是定义函数而非简单值的属性。

### 提示

前面的示例为属性使用了小写名称（如 address），为方法使用了混合大小写名称（printCard）。你可以为属性和方法名使用任何大小写，但这是一种表明 printCard 是方法而非普通属性的方式。

## 创建对象实例

现在让我们使用你刚刚创建的对象定义和方法。要使用对象定义，请使用 new 关键字创建一个新对象。这是你之前用于创建 Date 和 Array 对象的同一个关键字。

以下语句创建一个名为 tom 的新 Card 对象：

```
var tom = new Card("Tom Jones", "tom@jones.com",
  "123 Elm Street, Sometown ST 77777",
  "555-555-9876");
```

如你所见，创建对象非常简单。你只需调用 Card() 函数（即对象定义），并按最初定义的相同顺序输入所需属性（在此例中，参数为：name、email、address、phone）。

该语句执行后，你将拥有一个用于保存 Tom 信息的新对象。这个名为 tom 的新对象称为 Card 对象的实例。正如程序中可以有多个字符串变量一样，你定义的对象也可以有多个实例。

与其使用 new 关键字一次性指定名片的所有信息，不如事后分配数据。例如，以下脚本创建一个名为 holmes 的空 Card 对象，然后为其分配属性：

```
var holmes = new Card();
holmes.name = "Sherlock Holmes";
holmes.email = "sherlockholmes.com";
holmes.address = "221B Baker Street";
holmes.phone = "555-555-3456";
```

使用任一方法创建 Card 对象的实例后，你可以使用 printCard() 方法显示其信息。例如，此语句显示 tom 名片的属性：

```
tom.printCard();
```

## 亲自试一试

### 在对象中存储数据

现在你已经创建了一个用于存储名片的新对象和一个打印它们的方法。作为对象、属性、函数和方法的最终演示，你将在网页中使用此对象来显示多个名片的数据。

你的脚本需要包含 printCard 的函数定义，以及 Card 对象的函数定义。然后你将创建三个名片并在文档正文中打印它们。示例中将使用单独的 HTML 和 JavaScript 文件。清单 8.4 显示了完整的脚本。

### 清单 8.4 使用 Card 对象的示例脚本

```
// define the functions
function printCard() {
    var nameLine = "<strong>Name: </strong>" + this.name + "<br>";
    var emailLine = "<strong>Email: </strong>" + this.email + "<br>";
    var addressLine = "<strong>Address: </strong>" + this.address + "<br>";
    var phoneLine = "<strong>Phone: </strong>" + this.phone + "<br>";
    document.write(nameLine, emailLine, addressLine, phoneLine);
}

function Card(name,email,address,phone) {
    this.name = name;
    this.email = email;
    this.address = address;
    this.phone = phone;
    this.printcard = printCard;
}

// Create the objects
var sue = new Card("Sue Suthers", "sues@suthers.com", "123 Elm Street,",
    "Youtown ST 99999", "555-555-9876");
var fred = new Card("Fred Fanboy", "fred@fanboy.com", "233 Oak Lane,",
    "Sometown ST 99399", "555-555-4444");
var jimbo = new Card("Jimbo Jones", "jimbo@Jones.com", "233 Walnut Circle,",
    "Anotherville ST 88999", "555-555-1344");

// Now print them
sue.printCard();
fred.printCard();
jimbo.printCard();
```

请注意，printCard() 函数已稍作修改，以便标签以粗体显示，效果更佳。为准备使用此脚本，请将其保存为 cards.js。接下来，你需要在简单的 HTML 文档中包含 cards.js 脚本。清单 8.5 显示了此示例的 HTML 文档。

### 清单 8.5 Card 对象示例的 HTML 文件

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>JavaScript Business Cards</title>
</head>
<body>
<h1>JavaScript Business Cards</h1>
<p>JavaScript output coming up...</p>
<script type="text/javascript" src="cards.js"></script>
<p>External script output has ended.</p>
</body>
</html>
```

要测试完整脚本，请将此 HTML 文档保存到之前创建的 cards.js 文件所在的同一目录中，然后在浏览器中加载该 HTML 文档。此示例在浏览器中的显示如图 8.3 所示。

![](img/fd1a045802321d7c8ab685a617971216_226_0.png)

图 8.3
显示名片示例的输出。

## 扩展内置对象

JavaScript 包含一项功能，可让你扩展内置对象的定义。例如，如果你认为 String 对象不太符合你的需求，可以通过添加新属性或方法来扩展它。如果你正在创建一个使用大量字符串并以独特方式操作这些字符串的大型脚本，这可能非常有用，但你应谨慎使用，并且只有在有充分理由时才使用。

你可以使用 prototype 关键字向现有对象添加属性和方法。（原型是对象定义或构造函数的另一种叫法。）prototype 关键字使你能够在构造函数之外更改对象的定义。

例如，让我们向 String 对象定义添加一个方法。你将创建一个名为 heading 的方法，它将字符串转换为 HTML 标题。以下语句定义了一个名为 myTitle 的字符串：

```
var myTitle = "Fred's Home Page";
```

此语句会将 myTitle 字符串的内容作为 HTML 一级标题输出：document.write(myTitle.heading(1))；

清单 8.6 向 String 对象定义添加了一个 heading 方法，用于将字符串显示为标题，然后使用新方法显示三个标题。

### 清单 8.6 向 String 对象添加方法

```
<!DOCTYPE html>
<html lang="en">
<head>
<title>Test of Heading Method</title>
</head>
<body>
<script type="text/javascript">
function addHeading(level) {
var html = "h" + level;
var text = this.toString();
var opentag = "<" + html + ">";
var closetag = "</" + html + ">";
return opentag + text + closetag;
}
String.prototype.heading = addHeading;
document.write("This is a heading 1".heading(1));
document.write("This is a heading 2".heading(2));
document.write("This is a heading 3".heading(3));
</script>
</body>
</html>
```

首先，你定义 addHeading() 函数，它将充当新的字符串方法。它接受一个数字来指定标题级别。opentag 和 closetag 变量用于存储 HTML "开始标题标签" 和 "结束标题标签"，例如 <h1> 和 </h1>。

定义函数后，使用 prototype 关键字将其添加为 String 对象的方法。然后你可以在任何 String 对象上，事实上在任何 JavaScript 字符串上使用此方法。最后三条语句演示了这一点，它们将带引号的文本字符串显示为 1 级、2 级和 3 级标题。

如果将此文档加载到浏览器中，它应该看起来类似于图 8.4 所示的内容。

