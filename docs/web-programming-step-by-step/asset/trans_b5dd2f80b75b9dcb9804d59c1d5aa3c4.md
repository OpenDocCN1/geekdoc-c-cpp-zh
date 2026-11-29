

## 6.5 案例研究：词汇测验

本节我们将构建一个更大的程序，用于测试用户对GRE词汇单词的掌握情况。该程序与上一章中的“每日一词”案例研究有些相似。我们将使用相同的words.txt单词和定义文件，但这次我们不会简单地向用户展示一个随机单词及其定义，而是选择一个随机单词，向用户展示5个随机定义，并让他们猜测哪个是正确的。一旦用户提交答案，我们会告诉他/她是否正确，并提出另一个问题。页面将记录用户回答了多少个问题以及有多少个正确。图6.5显示了页面的期望外观。

### 马蒂的GRE词汇测验

不正确；palate的正确定义是：
"口腔顶部，将口腔与鼻腔分开"

您的得分：4 / 7

### loquacious - 形容词

- a. 话多的；啰嗦的
- b. 倾向于或旨在引起延迟的
- c. 多毛的
- d. 缺乏敏锐或敏捷的感觉或智力；迟钝的，愚蠢的；难以理解的；思想或表达不清晰或不精确的
- e. 效果；不再肥沃的；磨损的

### 图6.5 词汇测验页面的期望外观

像这样的复杂页面最好分阶段完成。以下是我们逐步解决这个问题的建议顺序：

- 1. 编写PHP代码，随机选择一个词性（名词、动词或形容词），然后从文件中随机抓取5个使用该词性的单词。
- 2. 在HTML页面上显示这5个单词供用户选择。
- 3. 添加HTML代码，以便用户可以提交对正确定义的猜测。
- 4. 编写PHP代码来处理提交的猜测，以便服务器可以识别猜测是否正确。
- 5. 增强我们的代码，以记录正确和错误答案的数量。

### 6.5.1 选择随机单词

为了对用户进行测验，我们需要能够从文件中选择5个随机单词以在页面上显示。我们可能应该选择5个使用相同词性的单词（全部形容词、全部名词等），这样用户就不能轻易通过这种方式排除一个定义。因此，我们的算法应该选择一个随机词性，打开输入文件，并反复抓取行，直到选择了5个共享相同词性的单词。

### 选择随机词性。

让我们假设词汇测验输入文件中的每个单词要么是名词、动词，要么是形容词。因此，我们只需要从这三个字符串中随机选择一个。从数组中随机选择一个元素的简单方法是打乱数组元素的顺序，然后抓取最后一个元素。我们可以使用PHP的shuffle函数随机化数组，并使用array_pop函数抓取最后一个元素，如下所示：

```
$parts_of_speech = array("noun", "verb", "adjective");
shuffle($parts_of_speech);
$answer_part = array_pop($parts_of_speech);
```

### 从输入文件中读取5个随机单词

现在是时候打开文件，读取其行，并选择5个使用此词性的随机行了。我们在上一章PHP案例研究中已经看到了一些类似的代码：你可能想回去复习一下。请回顾，文件包含由单词、其词性和其定义组成的行，由制表符分隔。示例6.41显示了输入文件words.txt的摘录。

| prothalamion | 名词 | 庆祝婚姻的歌曲 |
| --- | --- | --- |
| atrabilious | 形容词 | 易忧郁或带有忧郁的；阴郁的 |
| souse | 动词 | 腌制 |
| pyrrhic | 形容词 | 代价高昂到抵消了收益的 |

### 示例6.41 输入文件words.txt的摘录

我们将打开文件并使用file函数将其拆分为行。我们可以使用上面显示的相同shuffle技术随机重新排序行。在查看每一行时，我们将使用explode函数将其拆分为三个标记（单词、词性、定义）。如果当前行具有正确的词性，我们将把它添加到数组末尾，直到找到5个合法选择。

所有这些I/O代码都可以封装成一个接受输入文件名作为参数的函数。示例6.42显示了完整的函数。

```php
function read_words($filename) {
    $parts_of_speech = array("noun", "verb", "adjective");
    shuffle($parts_of_speech);
    $answer_part = array_pop($parts_of_speech);

    $lines = file($filename);
    shuffle($lines);

    $choices = array();
    while (count($choices) < 5) {
        $line = array_pop($lines);
        list($word, $part, $defn) = explode("\t", $line);

        if ($part == $answer_part) {
            $choices[] = $line;
        }
    }
    return $choices;
}
```

### 示例6.42 从输入文件中选择5个随机单词的函数

### 在页面上显示5个随机定义

现在让我们编写HTML来显示页面：这段代码将调用我们刚刚编写的read_words函数。该方法将返回一个包含5行的数组，包含要在页面上显示的5个合适的单词。我们将创建一个无序列表（ul），并使用foreach循环将每个5个定义显示在各自的li中作为单选按钮。由于这些单选按钮最终将成为用户提交的表单的一部分，我们将用查询参数名guess对它们进行标记。我们将在<?和?>之间的PHP表达式块中注入每个单词的定义到页面上。

请回顾本章前面提到的，当将单选按钮放入表单时，value属性尤其重要。如果我们不为5个选择中的每一个设置唯一的值，服务器将无法判断用户做出了哪个选择。最简单的解决方案是取每个定义的文本并将其作为值。我们可以这样做，因为定义中没有引号或<符号等特殊字符。（如果它们确实包含这样的字符，我们将不得不使用PHP的htmlspecialchars函数将其删除。）以下是相关代码：

```php
<ul>
<?php
$choices = read_words("words.txt");
foreach ($choices as $line) {
    list($word, $part, $defn) = explode("\t", $line);
    ?>
    <li><label>
    <input type="radio" name="guess" value="<?= $defn ?>"/> 
    <?= $defn ?>
    </label></li>
    <?php
}
?>
</ul>
```

我们还需要一种方法来决定向用户展示5个随机选择的单词中的哪一个。read_words返回的五个单词中任意一个都可以，所以让我们使用rand函数随机选择一个：

```php
$answer_index = rand(0, count($choices) - 1);
list($answer, $part, $defn) = explode("\t", $choices[$answer_index]);
```

让我们将这段代码注入到更大的HTML页面上下文中。页面将把其标题显示为h1，要猜测的单词及其词性显示为h2，表单中的5个选择列表，以及一个提交按钮。表单将提交回同一页面本身。示例6.43显示了代码。

```html
<!DOCTYPE html>
<html>
<head>
<title>GRE Vocab Quiz</title>
<link href="quiz.css" type="text/css" rel="stylesheet" />
</head>
<body>
<h1>Marty's GRE Vocab Quiz</h1>

<?php
$choices = read_words("words.txt");
$answer_index = rand(0, count($choices) - 1);
list($answer, $part, $defn) = explode("\t", $choices[$answer_index]);
?>

<h2><?= $answer ?> - <?= $part ?></h2>
<form action="quiz.php" method="post">
<ul id="choices">
<?php
foreach ($choices as $line) {
list($word, $part, $defn) = explode("\t", $line);
?>
<li><label>
<input type="radio" name="guess" value="<?= $defn ?>" />
<?= $defn ?> </label></li>
<?php
}
?>
</ul>
<div><input type="submit" value="Submit" /></div>
</form>
</body>
</html>
```

### 示例6.43 在表单中显示5个随机单词的HTML

表单正在向服务器提交新数据，这就是为什么post请求方法适用于此表单的原因。示例6.43中的HTML代码生成的页面看起来非常接近我们想要的效果。图6.6显示了到目前为止的输出。我们还对页面应用了一些CSS，大部分都很简单，包括对input[type="submit"]的属性选择器，以使提交按钮的文本更大更粗，从而更容易点击。

