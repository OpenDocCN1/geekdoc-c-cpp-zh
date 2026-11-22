

```
print $myCritter->getName();
?>
</body>
</html>
```

这个程序的一个新特性是它如何从另一个文件中包含 Critter 类定义。由于对象旨在被重复使用，将类放在自己的文件中是非常合理的。然后，任何想要使用该类的程序都可以简单地导入包含原始类定义的 PHP 文件。

## 从父类继承

你已经了解了封装和多态。面向对象编程（OOP）的第三个支柱是一个称为继承的概念。

继承用于在之前的工作基础上构建并为其添加新功能。它用于构建通用功能，同时允许变化。例如，在使用 Critters 编写游戏时，我在基础 Critter 类中定义所有事物共有的特征，然后为各种类型添加一堆子类。这些子类包含对基本行为的添加或偏离。再想想我前面在本章中提到的警车。汽车是基类，而警车是基类的扩展。

Inherit.php 程序为基础 Critter 类添加了一些新功能：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Glitter Critter</title>
</head>
<body>
<?php

// Incorporating Inheritance

//pull up the Critter class
include "critter.php";

//create new Glitter Critter based on Critter
class GlitterCritter extends Critter{
//add one method
function glow(){
print "<p>". $this->name . " gently shimmers...</p> \n";
} // end glow

//over-ride the setName method
function setName($newName){
$this->name = "Glittery " . $newName;
} // end setName

} // end GC class def

//make an instance of the new critter
$theCritter = new GlitterCritter("Gloria");

//GC has no constructor, so it 'borrows' from its parent

print "<p>Critter name: " . $theCritter->getName() . "</p> \n";

//invoke new glow method
$theCritter->glow();
?>
</body>
</html>
```

程序首先包含之前设计的 Critter 类。我现在可以创建该类的实例，但我心中有更巧妙的想法。我想创建一种会发光的新 Critter 类型。我将称其为 GlitterCritter。（我也为 BitterCritter、BitterCritter 和 SpitterCritter 编写了原型，但我决定不将它们包含在书中。）

我定义 GlitterCritter 就像定义其他任何类一样，除了使用 extends 关键字：

```
class GlitterCritter extends Critter{
```

除非我另行说明，否则 GlitterCritter 将表现得就像一个普通的 Critter。它会自动从父类继承所有属性、方法，甚至构造函数。extends 关键字表示 GlitterCritter 是 Critter 类的扩展或改进。我向该类添加了两个方法。一个全新的方法称为 glow()。原始 Critter 类没有 glow() 方法。另一个方法称为 setName()。原始 Critter 类也有一个 setName() 方法。当你运行程序时，你会看到类似图 7.10 的页面。

![](img/0491b556bd59d854a92ff3f00714cc3a_305_0.png)

**图 7.10**
GlitterCritter 有一些新把戏，并从原始 Critter 借用了其他功能。

由于 GlitterCritter 基于 Critter，并且我正在创建 GlitterCritter 的实例，$theCritter 的默认行为就像普通 Critter 一样。GlitterCritter 没有构造函数，因此它使用 Critter 的构造函数。当我添加 glow() 方法时，GlitterCritter 能够做其父类无法做到的事情。当我创建一个与父类中方法同名的新方法时，新方法会覆盖原始方法，从而改变行为。请注意，我根本没有更改构造函数，但由于构造函数调用 addName() 方法，GlitterCritter 的名称都以 Glitter 开头。

> ## 现实世界中
> 
> 关于 OOP 已经写了整本书。本章旨在激发你对这种编程风格所提供的强大功能和灵活性的兴趣。我鼓励你阅读更多关于 OOP 的内容，并研究比 PHP 更完整地支持该范式的语言。

## 构建 SUPERHTML 类

现在你对面向对象方法有了一些了解，可以查看 SuperHTML 的内部工作原理。虽然该类有大量代码，但一切都由非常简单的代码元素组成。该类的面向对象特性才是其真正强大的地方。当你浏览代码时，我会就可以改进代码的领域或扩展类的方式提出建议。

## 总体策略

SuperHTML 对象是一个关于构建完整 XHTML 页面的类。该类的一个实例表示正在构建的页面。少数方法用于定义常规结构（buildTop()、buildBottom()、startForm() 等等）。大多数方法用于向页面添加特定的 XHTML 元素。大多数常见的 HTML 结构都有相应的方法。例如，你可以使用 h1("my headline"); 来创建包含文本 "my headline" 的一级标题。还有类似的函数可用于轻松创建列表、表格、表单元素等。

除了立即将这些元素添加到页面的函数之外，还有构建结构并将其作为字符串返回的变体。如果你想查看函数将创建什么代码，但又不希望将其直接添加到正在构建的页面，这些函数非常有用。所有这些函数都以 g 开头（代表 "get"），因此除了自动将文本框添加到页面的 textBox() 方法之外，还有一个 gTextBox() 方法，它返回用于构建文本框的代码。

如果你想嵌套元素，g 函数非常有用，例如：

```
$s->tag("div".
$s->gTag("p", "hi there");
```

这段代码将在 div 内生成一个段落标签。

最后，getPage() 方法返回包含整个页面的大字符串。通常你会最后调用此方法，并用它来显示页面或将其保存到文件。

该类文件旨在被其他程序包含，因此我删除了其中所有不必要的 HTML 和 PHP 代码。文件中唯一的内容是类定义。

```
<?php
// SuperHTML Class Def
// Andy Harris
// PHP / MySQL Programming for the Absolute Beginner
// 3rd Ed. (Now XHTML strict compliant)
class SuperHTML{

//properties
var $title;
var $thePage;
```

你可能会惊讶于整个 SuperHTML 类只有两个属性。它可以有更多，但我不需要它们来获得我想要的基本功能。title 属性保存页面标题，该标题既作为标题也作为一级标题出现。thePage 属性很特殊，因为它是一个字符串变量，包含生成的 HTML 输出的所有代码。

## 创建构造函数

你可能会期望一个复杂对象有一个复杂的构造函数，但未必如此。

```
function __construct($title = "Super HTML"){
//constructor
$this->setTitle($title);
} // end constructor
```

构造函数使用当前未定义的 setTitle() 方法将临时标题值复制到 title 属性。

## 操作属性

你会期望找到属性的访问方法，SuperHTML 有几个。有 setTitle()、getTitle() 和 getPage() 方法。但是，没有显式的 setPage() 方法，因为我打算让程序员通过所有其他方法逐步构建页面。

```
function getTitle(){
return $this->title;
} // end getTitle
```

```
function setTitle($title){
$this->title = $title;
} // end setTitle
```

```
function getPage(){
return $this->thePage;
} // end getPage
```

这些方法中的每一个都很简单。你可以通过检查可能的非法值或添加默认值来改进它们。

## 添加文本

SuperHTML 程序不会打印任何内容。它所做的只是创建一个大字符串（`thePage`），并允许程序员检索该页面。

`addText()` 函数将输入的任何内容（以及尾随换行符）添加到 `$thePage` 的末尾。与该类中的大多数函数一样，`g` 版本会返回带有换行符的值，但不会向 `$thePage` 写入任何内容。

`gAddText()` 方法不是必需的，但我为了完整性而包含了它。

```
function addText($content){
//given any text (including HTML markup)
//adds the text to the page
$this->thePage .= $content;
$this->thePage .= "\n";
} // end addText
```

```
function gAddText($content){
//given any text (including HTML markup)
//returns the text
$temp= $content;
$temp .= "\n";
return $temp;
} // end addText
```

## 构建页面顶部

我制作的几乎每个网页的顶部都几乎相同，因此我想要一个函数来自动构建这些内容。`buildTop()` 方法采用我所有喜欢的页面开始代码的多行字符串，并使用 `addText()` 方法将其添加到页面。

```
function buildTop(){
$cssfile = str_replace(" ", "-", $this->title);
$temp = <<<HERE
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
```

