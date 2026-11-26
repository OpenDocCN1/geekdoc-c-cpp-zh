

## 使用对象简化脚本编写

虽然 JavaScript 的变量和数组是存储数据的多功能方式，但有时您需要更复杂的结构。例如，假设您正在创建一个脚本来处理名片数据库，该数据库包含各种人的姓名、地址和电话号码。

如果您使用普通变量，则需要为数据库中的每个人创建几个单独的变量：一个姓名变量、一个地址变量，等等。这会非常令人困惑。

数组会略有改善。您可以有一个姓名数组、一个地址数组和一个电话号码数组。数据库中的每个人在每个数组中都会有一个条目。这会更方便，但仍不完美。

使用对象，您可以使存储数据库的变量像名片一样合乎逻辑。每个人都由一个 Card 对象表示，该对象具有姓名、地址和电话号码的属性。您甚至可以向对象添加方法来显示或处理信息。

在以下部分中，您将使用 JavaScript 实际创建 Card 对象及其属性和方法。本章稍后，您将在脚本中使用 Card 对象来显示数据库中几个成员的信息。

### 定义对象

创建对象的第一步是为其及其属性命名。我们已经决定将该对象称为 Card 对象。每个对象将具有以下属性：

- name
- address
- workphone
- homephone

在 JavaScript 程序中使用此对象的第一步是创建一个函数来生成新的 Card 对象。此函数称为对象的构造函数。以下是 Card 对象的构造函数：

```
function Card(name,address,work,home) {
this.name = name;
this.address = address;
this.workphone = work;
this.homephone = home;
}
```

构造函数是一个简单的函数，它接受参数来初始化新对象，并将其分配给相应的属性。该函数从调用该函数的语句中接受多个参数，然后将其作为对象的属性进行分配。因为该函数名为 Card，所以该对象是 Card 对象。

请注意 `this` 关键字。每当您创建对象定义时都会使用它。使用 `this` 来引用当前对象——即函数正在创建的对象。

### 定义对象方法

接下来，您将创建一个方法来处理 Card 对象。因为所有 Card 对象都将具有相同的属性，所以有一个以整齐格式打印属性的函数可能很方便。让我们将此函数称为 PrintCard。

您的 PrintCard 函数将用作 Card 对象的方法，因此您不需要请求参数。相反，您可以再次使用 `this` 关键字来引用当前对象的属性。以下是 PrintCard() 函数的函数定义：

```
function PrintCard() {
line1 = "Name: " + this.name + "<br/>\n";
line2 = "Address: " + this.address + "<br/>\n";
line3 = "Work Phone: " + this.workphone + "<br/>\n";
line4 = "Home Phone: " + this.homephone + "<br/>\n";
document.write(line1, line2, line3, line4);
}
```

此函数只是从当前对象 (`this`) 读取属性，为每个属性打印标题，然后换行。

您现在有一个打印名片的函数，但它尚未正式成为 Card 对象的方法。您需要做的最后一件事是将 PrintCard 纳入 Card 对象的函数定义中。以下是修改后的函数定义：

```
function Card(name, address, work, home) {
this.name = name;
this.address = address;
this.workphone = work;
this.homephone = home;
this.PrintCard = PrintCard;
}
```

**提示**
前一个示例对属性使用小写名称（如 workphone），对方法使用大写名称（PrintCard）。您可以对属性和方法名称使用任何大小写，但这是一种明确 PrintCard 是方法而非普通属性的方法。

添加的语句看起来就像另一个属性定义，但它引用的是 PrintCard 函数。只要使用其自身的函数定义定义了 PrintCard 函数，这就会起作用。方法本质上是定义函数而非简单值的属性。

### 创建对象实例

现在让我们使用您刚刚创建的对象定义和方法。要使用对象定义，您需要创建一个新对象。这是通过 `new` 关键字完成的。这是您之前用于创建 Date 和 Array 对象的同一个关键字。

以下语句创建一个名为 tom 的新 Card 对象：

```
tom = new Card("Tom Jones", "123 Elm Street", "555-1234", "555-9876");
```

如您所见，创建对象很容易。您所要做的就是调用 `Card()` 函数（对象定义）并按定义的相同顺序提供所需的属性。

此语句执行后，将创建一个新对象来保存 Tom 的信息。这称为 Card 对象的实例。就像程序中可以有多个字符串变量一样，您定义的对象也可以有多个实例。

与其使用 `new` 关键字一次性指定名片的所有信息，不如在事后分配它们。例如，以下脚本创建一个名为 holmes 的空 Card 对象，然后为其分配属性：

```
holmes = new Card();
holmes.name = "Sherlock Holmes";
holmes.address = "221B Baker Street";
holmes.workphone = "555-2345";
holmes.homephone = "555-3456";
```

使用这两种方法之一创建 Card 对象实例后，您可以使用 `PrintCard()` 方法来显示其信息。例如，此语句显示 tom 名片的属性：

```
tom.PrintCard();
```

### 扩展内置对象

JavaScript 包含一项功能，可让您扩展内置对象的定义。例如，如果您认为 `String` 对象不太符合您的需求，可以扩展它，添加新属性或方法。如果您正在创建一个使用大量字符串的大型脚本，这可能非常有用。

您可以使用 `prototype` 关键字向现有对象添加属性和方法。（原型是对象定义或构造函数的另一种名称。）`prototype` 关键字使您能够在构造函数之外更改对象的定义。

例如，让我们向 `String` 对象定义添加一个方法。您将创建一个名为 `heading` 的方法，它将字符串转换为 HTML 标题。以下语句定义了一个名为 `title` 的字符串：

```
title = "Fred's Home Page";
```

此语句将把 `title` 字符串的内容作为 HTML 1 级标题输出：

```
document.write(title.heading(1));
```

### 清单 17.4 向 String 对象添加方法

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE HTML PUBLIC "-//W3C//DTD XHTML 1.1//EN"
"http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Test of Heading Method</title>
</head>
<body>
<script type="text/javascript">
function addhead( level) {
html = "h" + level;
title = this.toString();
start = "<" + html + ">";
stop = "</" + html + ">";
return start + title + stop;
}
String.prototype.heading = addhead;
document.write("This is a heading 1".heading(1));
document.write("This is a heading 2".heading(2));
document.write("This is a heading 3".heading(3));
</script>
</body>
</html>
```

首先，您定义 `addhead()` 函数，它将作为新字符串变量。它接受一个数字来指定标题级别。`start` 和 `stop` 变量用于存储 HTML“开始标题”和“结束标题”标签，例如 `<h1>` 和 `</h1>`。

定义函数后，使用 `prototype` 关键字将其添加为 `String` 对象的方法。然后，您可以在任何 `String` 对象上使用此方法，实际上可以在任何 JavaScript 字符串上使用。最后三条语句演示了这一点，它们将带引号的文本字符串显示为 1 级、2 级和 3 级标题。

### 亲自尝试：在对象中存储数据

现在，您已创建一个新对象来存储名片和一个打印它们的方法。作为对象、属性、函数和方法的最终演示，您现在将在网页中使用此对象来显示多个名片的数据。您的脚本需要包含 `PrintCard` 的函数定义，以及 `Card` 对象的函数定义。然后，您将创建三个名片并在文档正文中打印它们。本示例将使用单独的 HTML 和 JavaScript 文件。清单 17.5 显示了完整的脚本。

### 清单 17.5 使用 Card 对象的示例脚本

```
// define the functions
function PrintCard() {
line1 = "<strong>Name:</strong> " + this.name + "<br/>\n";
line2 = "<strong>Address:</strong> " + this.address + "<br/>\n";
line3 = "<strong>Work Phone:</strong> " + this.workphone + "<br/>\n";
line4 = "<strong>Home Phone:</strong> " + this.homephone + "<br/>\n";
document.write(line1, line2, line3, line4);
}
function Card(name,address,work,home) {
this.name = name;
this.address = address;
this.workphone = work;
this.homephone = home;
this.PrintCard = PrintCard;
}
// Create the objects
sue = new Card("Sue Suthers", "123 Elm Street", "555-1234", "555-9876");
phred = new Card("Phred Madsen", "233 Oak Lane", "555-2222", "555-4444");
henry = new Card("Henry Tillman", "233 Walnut Circle", "555-1299",
"555-1944");
// And then them
sue.PrintCard();
phred.PrintCard();
henry.PrintCard();
```

