

```php
//make an instance of the critter
$theCritter = new Critter();

//print original name
print "<p>Initial name: " . $theCritter->getName() . "</p>\n";

print "<p>Changing name...</p>\n";
$theCritter->setName("Melville");
print "<p>New name: " . $theCritter->getName() . "</p>\n";

?>
</body>
</html>
```

这段代码生成图 7.9 所示的输出。

![](img/0491b556bd59d854a92ff3f00714cc3a_298_0.png)

创建方法的基本技术是在类定义的上下文中构建一个函数。该函数随后成为类的方法。

## 保护您的数据

面向对象程序员倾向于保护关键变量并控制对这些变量的访问。这可以防止错误并鼓励代码重用。请注意本程序中 $name 变量的创建方式。这是一个微妙但至关重要的区别：

```
private $name;
```

private 关键字是仅用于对象定义的特殊修饰符。它指示指定变量只能在对象内部引用。也就是说，一旦你创建名为 myCritter 的对象实例，就无法再直接访问 name 属性。相反，你将使用特殊方法来修改和检索名称。这些方法将确保 name 具有合法值。

## 构建构造函数

大多数类中定义的第一个函数称为构造函数。构造函数是用于构建对象的特殊方法。你希望对象首次出现时执行的任何代码都应放在构造函数中。最常见的是使用构造函数来初始化属性，因此我为 Critter 类这样做：

```
function __construct($handle = "anonymous"){
$this->name = $handle;
} // end constructor
```

要指定函数是类构造函数，它应命名为 __construct。（即 construct 前面加两个下划线。）

构造函数的 __construct 名称是在 PHP 5 中添加的。如果你使用的是更早版本的 PHP，构造函数将与类同名，但仍然是在类中定义的函数。

构造函数通常用于初始化属性——在此例中是 name 属性。每当你使用 new() 关键字创建类的实例时，都会调用该类的构造函数。请注意，构造函数接受一个参数。如果你想在任何 PHP 函数中使参数可选，请为参数分配默认值，就像我在这里所做的那样。这是 PHP 实现多态性的一种巧妙方式。

构造函数的另一个优点是它保证 name 属性会有值。你不能拥有一个没有名称的对象。即使用户在没有名称的情况下创建实例，名称也会自动设置为 "anonymous"。

this 关键字引用当前实例，因此 $this->name 意味着“当前对象的 name 属性”。通常，当你在对象定义内部时，使用 $this 变量引用对象的属性和方法；而在对象定义外部时，则使用实例变量名。

## 创建属性设置器

setName() 方法是属性访问方法的示例，它允许你通过方法更改属性。setName() 的代码非常简洁：

```
function setName($newName){
$this->name = $newName;
} // end setName
```

设置器方法通常以 set 开头，并且始终接受一个参数。参数是用户想要更改的值。在方法内部，我修改与 name 属性关联的实际实例变量。访问方法很有用，因为在进行任何属性更改之前，我可以对信息进行多种测试。例如，如果我决定所有 critter 名称都应少于五个字符，我可以修改 setName() 以强制执行该规则。

```
function setName($newName){
if (strlen($newName) > 5){
$newName = substr($newName, 0, 5);
} // end if
$this->name = $newName;
} // end setName
```

这是一个琐碎的示例，但访问方法可以在防止某些类型的问题方面发挥很大作用。例如，如果你的程序期望数字输入却得到一个字符串，你的访问方法可以悄悄地（或者如果你愿意，不那么悄悄地）将值更改为合法的值，而不会导致程序崩溃。使用访问方法可以是为类添加多态性的绝佳方式。如果你使用的是带有访问方法的类，你应该始终使用它们，而不是直接修改属性。如果你直接修改属性，你就是在绕过访问方法提供的安全网。

## 构建用于检索属性值的 Getter 方法

还有返回属性值的方法也很好。这些方法称为 getter 方法，通常非常直接，例如：

```
function getName(){
return $this->name;
} // end getName
```

getName() 方法只是返回相应属性的值。这很有用，因为你可能有返回相同值的不同方式。有时你可能有一个实际上不存在的属性的 getter！例如，如果你正在创建一个圆类，它可能有 setRadius()、getRadius()、getArea() 和 getCircumference() 方法。用户应该能够读写圆的半径，并能够读取周长和面积。这些值实际上并不存储在类中，因为它们是从半径派生的。使用该类的程序员不需要知道或关心这一点，只需知道有些属性是可读写的，有些是只读的。

## 使用访问方法操作属性

有了 getter 和 setter 方法，操作对象的属性就很容易了。

```
//make an instance of the critter
$theCritter = new Critter();

//print original name
print "<p>Original name: " . $theCritter->getName() . "</p>\n";

print "<p>Changing name...</p>\n";
$theCritter->setName("Melville");
print "<p>New name: " . $theCritter->getName() . "</p>\n";
?>
</body>
</html>
```

任何时候我想更改名称，我都会调用 setName() 方法。要检索名称，我使用 getName() 方法。

![](img/0491b556bd59d854a92ff3f00714cc3a_301_0.png)

> 请注意，“get”和“set”这两个术语在使用类的程序员的语境中才有意义，而不是在设计类的程序员的语境中。大多数对象的目标受众是程序员，而不是普通公众。当你构建一个对象时，你正在编写代码来让程序员的工作更轻松。

## 重用类文件

面向对象编程用于节省程序员的时间。基本思想是构建一个或两个有用的类，并将它们放在各自的 PHP 文件中。然后，所有想要使用该类的其他程序都可以导入该文件。

例如，我将把 Critter 定义放在它自己的文件中，如下所示：

```
<?php
// Critter definition

//define the critter class
class Critter{

    var $name;

    function __construct($handle = "anonymous"){
        $this->setName($handle);
    } // end constructor

    function setName($sNewName){
        $this->name = $sNewName;
    } // end setName

    function getName(){
        return $this->name;
    } // end getName

} // end Critter class
?>
```

请注意，这里没有 HTML 也没有使用类的代码。此文件仅在普通 PHP 标签内包含类的定义。一旦我将类定义安全地存储在文件中，我就可以轻松重用它。我在 Critter 类定义中做了一处微小但有用的更改：请注意，构造函数不再直接设置 name 属性，而是改用 setName 方法。为了看看这是如何工作的，快速看一下 includeCritter.php：

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Include Critter</title>
</head>
<body>
<?php
include "critter.php";
$myCritter = new Critter("Jonathan");
```
