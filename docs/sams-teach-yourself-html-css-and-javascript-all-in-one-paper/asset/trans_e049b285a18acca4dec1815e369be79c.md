

## 创建对象

当你在上一章中创建数组时，使用了以下JavaScript语句：

```
scores = new Array(4);
```

new关键字告诉JavaScript解释器使用一个函数——在这里，是内置的Array函数——来创建对象。你将在本章后面为自定义对象创建一个函数。

## 对象属性和值

每个对象有一个或多个属性——本质上，是将存储在对象内的变量。例如，在第15章中，你学到location.href属性会给你当前文档的URL。href属性是DOM中Location对象的属性之一。

你还使用过String对象的length属性，如下一章中的示例所示：

```
test = "This is a test.";
document.write(test.length);
```

与变量一样，每个对象属性都有一个值。要读取属性的值，只需在任何表达式中包含对象名和属性名，用句点分隔，如前面的test.length所示。你可以使用=运算符更改属性的值，就像变量一样。下面的示例通过更改location.href属性将浏览器发送到新URL：

```
location.href="http://www.google.com/";
```

> 注意
> 对象也可以是另一个对象的属性。这称为子对象。

## 理解方法

除了属性，每个对象可以有一个或多个方法。这些是处理对象数据的函数。例如，下面的JavaScript语句会重新加载当前文档，如你在第15章中所学：

```
location.reload();
```

当你使用reload()时，你正在使用location对象的方法。与普通函数一样，方法可以接受括号中的参数，并可以返回值。

## 使用对象简化脚本

尽管JavaScript的变量和数组是存储数据的多功能方式，但有时你需要更复杂的结构。例如，假设你正在创建一个脚本来处理名片数据库，其中包含各种人的姓名、地址和电话号码。

如果你使用普通变量，你需要为数据库中的每个人创建几个独立的变量：一个姓名变量、一个地址变量，等等。这会非常混乱。

数组会略有改善。你可以有一个姓名数组、一个地址数组和一个电话号码数组。数据库中的每个人在每个数组中都会有一个条目。这会更方便，但仍不完美。

使用对象，你可以使存储数据库的变量像名片一样合乎逻辑。每个人都由一个Card对象表示，该对象具有姓名、地址和电话号码的属性。你甚至可以向对象添加方法来显示或处理信息。

在以下部分中，你将使用JavaScript实际创建Card对象及其属性和方法。本章后面，你将在脚本中使用Card对象来显示数据库中几个成员的信息。

### 定义对象

创建对象的第一步是为其及其属性命名。我们已经决定将该对象称为Card对象。每个对象将具有以下属性：

- name
- address
- workphone
- homephone

在JavaScript程序中使用此对象的第一步是创建一个函数来生成新的Card对象。这个函数称为对象的构造函数。以下是Card对象的构造函数：

```
function Card(name,address,work,home) {
this.name = name;
this.address = address;
this.workphone = work;
this.homephone = home;
}
```

构造函数是一个简单的函数，它接受参数来初始化新对象，并将它们分配给相应的属性。该函数从调用该函数的语句中接受几个参数，然后将它们作为对象的属性进行分配。因为该函数名为Card，所以该对象是Card对象。

注意this关键字。每当你创建对象定义时都会使用它。使用this来引用当前对象——即函数正在创建的对象。

### 定义对象方法

接下来，你将创建一个方法来处理Card对象。因为所有Card对象都将具有相同的属性，所以有一个以整洁格式打印属性的函数可能很方便。让我们将此函数称为PrintCard。

你的PrintCard函数将作为Card对象的方法使用，因此你不需要请求参数。相反，你可以再次使用this关键字来引用当前对象的属性。以下是PrintCard()函数的函数定义：

```
function PrintCard() {
line1 = "Name: " + this.name + "<br />\n";
line2 = "Address: " + this.address + "<br />\n";
line3 = "Work Phone: " + this.workphone + "<br />\n";
line4 = "Home Phone: " + this.homephone + "<br />\n";
document.write(line1, line2, line3, line4);
}
```

此函数只是从当前对象(this)读取属性，为每个属性打印一个标题，然后换行。

现在你有一个打印名片的函数，但它还不是Card对象的正式方法。你需要做的最后一件事是将PrintCard作为Card对象函数定义的一部分。以下是修改后的函数定义：

```
function Card(name,address,work,home) {
this.name = name;
this.address = address;
this.workphone = work;
this.homephone = home;
this.PrintCard = PrintCard;
}
```

提示 前面的示例对属性使用小写名称（如workphone），对方法使用大写名称（PrintCard）。你可以为属性和方法名使用任何大小写，但这是一种明确PrintCard是方法而非普通属性的方式。

添加的语句看起来就像另一个属性定义，但它引用PrintCard函数。只要PrintCard函数有其自己的函数定义，这就会起作用。方法本质上是定义函数而非简单值的属性。

### 创建对象实例

现在让我们使用你刚刚创建的对象定义和方法。要使用对象定义，你需要创建一个新对象。这是通过new关键字完成的。这是你已经用来创建Date和Array对象的同一个关键字。

下面的语句创建一个名为tom的新Card对象：

```
tom = new Card("Tom Jones", "123 Elm Street", "555-1234", "555-9876");
```

如你所见，创建对象很简单。你所要做的就是调用Card()函数（对象定义），并按定义中的相同顺序提供所需的属性。

该语句执行后，将创建一个新对象来保存Tom的信息。这称为Card对象的一个实例。就像程序中可以有多个字符串变量一样，你定义的对象也可以有多个实例。

与其使用new关键字指定名片的所有信息，不如在事后分配它们。例如，下面的脚本创建一个名为holmes的空Card对象，然后分配其属性：

```
holmes = new Card();
holmes.name = "Sherlock Holmes";
holmes.address = "221B Baker Street";
holmes.workphone = "555-2345";
holmes.homephone = "555-3456";
```

使用任一方法创建Card对象的实例后，你可以使用PrintCard()方法显示其信息。例如，此语句显示tom名片的属性：

```
tom.PrintCard();
```

### 扩展内置对象

JavaScript包含一项功能，使你能够扩展内置对象的定义。例如，如果你认为String对象不太符合你的需求，你可以扩展它，添加新属性或方法。如果你正在创建一个使用大量字符串的大型脚本，这可能非常有用。

你可以使用prototype关键字向现有对象添加属性和方法。（*原型*是对象定义或构造函数的另一种称呼。）prototype关键字使你能够在构造函数之外更改对象的定义。

例如，让我们向String对象定义添加一个方法。你将创建一个名为heading的方法，它将字符串转换为HTML标题。下面的语句定义一个名为title的字符串：

```
title = "Fred's Home Page";
```

此语句将把title字符串的内容作为HTML 1级标题输出：

```
document.write(title.heading(1));
```

### 清单17.4 向String对象添加方法

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.1//EN"
 "http://www.w3.org/TR/xhtml11/DTD/xhtml11.dtd">
<html xmlns="http://www.w3.org/1999/xhtml" xml:lang="en">
<head>
<title>Test of Heading Method</title>
</head>
<body>
<script type="text/javascript">
function add_heading(level) {
 this = this.toString();
 text = this.toString();
 start = "<" + html + ">";
 stop = "</" + html + ">";
 return start + text + stop;
 }
String.prototype.heading = add_heading;
document.write ("This is a heading 1".heading(1));
document.write ("This is a heading 2".heading(2));
document.write ("This is a heading 3".heading(3));
</script>
</body>
</html>
```

