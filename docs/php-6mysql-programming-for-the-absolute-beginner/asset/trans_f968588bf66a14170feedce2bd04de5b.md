

无需担心函数外部的任何内容。如果你在函数内部创建变量，一旦离开函数，该变量就会销毁。这可以防止许多错误潜入你的代码。

函数如此自包含的弊端在于，当你希望它们处理外部数据时，问题就显现出来了。你可以通过几种方式实现这一点。

- 向函数发送参数，这允许你确定函数启动时发送给它的一个或多个值。
- 为函数提供返回值。

图3.15所示的param程序展示了“这位老人”歌曲的另一种形式。尽管用户可能同样 unaware，但这个更复杂的程序与第一个“这位老人”程序之间存在一些重要差异。

## 检查Param.php程序

你可以创建更高效的函数。图3.15展示了“这位老人”歌曲的另一个版本，对用户来说看起来是一样的，但底层使用了更高效的结构。

![](img/0491b556bd59d854a92ff3f00714cc3a_106_0.png)

图3.15
这看起来像是同一位老人，但
这个更好。

请注意，图3.15的输出比3.14更长，但生成这个更长输出的代码却更短。

```
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">
<html lang="EN" dir="ltr" xmlns="http://www.w3.org/1999/xhtml">
<head>
<title>Param Old Man</title>
</head>
<body>
<h1>Param Old Man </h1>
<h3>Demonstrates use of function parameters</h3>
<?php
print verse(1);
print chorus();
print verse(2);
print chorus();
print verse(3);
print chorus();
print verse(4);
print chorus();

function verse($stanza){
switch ($stanza){
case 1:
$place = "thumb";
break;
case 2:
$place = "shoe";
break;
case 3:
$place = "knee";
break;
case 4:
$place = "door";
break;
default:
$place = "I don't know where";
} // end switch

$output = <<<HERE
<p>
This old man, he played $stanza<br />
He played knick-knack on my $place
</p>
HERE;
return $output;
} // end verse

function chorus(){
$output = <<<HERE
<p>
...with a knick-knack<br />
paddy-whack<br />
give a dog a bone<br />
this old man came rolling home<br />
</p>
HERE;
return $output;
} // end chorus

?>
</body>
</html>
```

### 查看主代码体中的封装

这段代码相比之前的版本有许多改进。首先，看看主代码体，它是这样的：

```
print verse(1);
print chorus();
print verse(2);
print chorus();
print verse(3);
print chorus();
print verse(4);
print chorus();
```

该程序先打印第一节，然后是副歌，接着是第二节，然后是副歌，依此类推。如何生成所有这些内容的细节留给各个函数处理。这是封装的一个示例。封装很好，因为它允许你在多个层次上思考问题。在最高层次上，你关注主要思想（打印节和副歌），但不太关心确切的细节。当你谈论自己的一天时，也会使用同样的技巧：“我开车去上班，开了几次会，去吃了午饭，还上了一节课。”你通常不会描述每个任务的每个细节。每个主要任务以后可以分解为其组成部分的任务。（如果有人问，你可以详细描述会议：“我拿了杯咖啡，看起来正在PDA上疯狂做笔记，在纸牌游戏中创下新高分的同时假装在做笔记，在议程上涂涂画画，并在演示期间打瞌睡。”）

### 返回值：chorus()函数

代码主体部分另一个有趣的地方是使用了`print()`函数。在上一个程序中，我直接写了`chorus()`，程序就打印了那节。在这个程序中，我做得略有不同。`chorus()`函数实际上并没有向屏幕打印任何内容。相反，它将副歌作为一个大字符串创建出来，并将该值返回给程序，程序可以随意处理它。

这种行为对你来说并不新鲜。想想`rand()`函数。它总是向程序返回一个值。这个程序中的函数工作方式相同。再看一下`chorus()`函数，你就明白我的意思了：

```
function chorus(){
    $output = <<<HERE
    <p>
    ...with a knick-knack<br />
    paddy-whack<br />
    give a dog a bone<br />
    this old man came rolling home<br />
    </p>
    HERE;
    return $output;
} // end chorus
```

我先在函数中创建一个名为$output的新变量。你可以在函数内部通过提及变量名来创建变量，就像在程序主体中一样。但是，函数内部创建的变量在函数结束后就失去了意义。这很好，因为这意味着函数内部的变量仅属于该函数。你不必担心变量是否已经在程序的其他地方存在。你也不必担心如果错误地修改了现有变量可能出现的各种问题。我使用<<<HERE结构将一个长字符串（歌曲的实际副歌）赋值给$output变量。

函数的最后一行使用return语句将$output的值返回给程序。任何函数都可以以return语句结束。return关键字后面的任何值都会传递给程序。这是你的函数向主程序传递信息的一种方式。

### 在verse()函数中接受参数

更新版“这位老人”程序中最高效的部分是verse()函数。我没有为每一节编写不同的函数，而是编写了一个可以处理所有节的函数。在仔细分析歌曲后，我注意到每一节与其他节非常相似。区分每一节的唯一因素是老人演奏了什么（始终是节号）以及他在哪里演奏（与节号押韵的东西）。如果我能指定要演奏哪一节，生成正确的节应该很容易。

请注意，当主体调用verse()函数时，它总是在括号中指定一个节号。例如，它引用了verse(1)和verse(3)。这些命令都会调用verse函数，但它们向函数发送不同的值（1和3）。再看一下verse()函数的代码，看看函数如何响应这些输入：

```
function verse($stanza){
switch ($stanza){
case 1:
$place = "thumb";
break;
case 2:
$place = "shoe";
break;
case 3:
$place = "knee";
break;
case 4:
$place = "door";
break;
default:
$place = "I don't know where";
} // end switch

$output = <<<HERE
<p>
This old man, he played $stanza<br />
He played knick-knack on my $place
</p>
HERE;
return $output;
} // end verse
```

在这个函数中，我在函数定义中将$stanza指定为参数。参数只是与函数关联的变量。如果你创建一个带有参数的函数，那么每次调用函数时都必须提供某种值。参数变量会自动从主体接收值。例如，如果程序说verse(1)，则会调用verse函数，$stanza变量包含值1。然后，我使用switch语句根据$stanza的值填充$place变量。最后，我使用$stanza和$place变量创建了$output变量，并返回了$output的值。

![](img/0491b556bd59d854a92ff3f00714cc3a_111_0.png)

你可以创建带有多个参数的函数。只需在函数定义的括号内声明多个变量，并确保使用适当数量的参数调用函数。确保用逗号分隔参数。

## 管理变量作用域

你已经学习了一些让主程序与函数共享变量信息的方法。除了参数传递之外，有时你希望函数能够访问在主程序中创建的变量。这一点尤其正确，因为PHP自动创建的所有变量（例如来自表单的变量）都是在主级别生成的。当你希望函数使用在主级别创建的变量时，必须告诉PHP。这些程序级变量也称为全局变量。

![](img/0491b556bd59d854a92ff3f00714cc3a_111_1.png)

如果你用过其他语言编程，肯定会被PHP处理全局变量的方式搞混。在大多数语言中，在主级别创建的任何变量都会自动对每个函数可用。在PHP中，你必须在函数内部指定变量将在函数外部共享。

