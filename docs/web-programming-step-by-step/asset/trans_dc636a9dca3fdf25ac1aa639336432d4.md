

快速，因为它会在下载图像文件之前知道要为图像分配多少屏幕空间。示例 2.10 演示了设置了其他属性的图像。

```html
<p>
I wish I could snowboard as well as this guy:
<img src="images/snowboarder.jpg" alt="a snowboarder"
title="snowboarding picture from sierrasnowboard.com"
width="400" height="120" />
</p>
```

![](img/b9238616310716971170a44e5b96fc70_41_0.png)

我希望我能像这个家伙一样滑雪板滑得好：

### 示例 2.10 带有其他属性的图像

一些新的 Web 程序员错误地在相对 URL 前面加上一个前导 /。例如，考虑以下两个 URL，第一个指向名为 index.html 的网页，第二个指向名为 smiley.gif 的图像，该图像位于相对于网页的 images 子文件夹中：

```
http://www.example.com/mysite/files/index.html
http://www.example.com/mysite/files/images/smiley.gif
```

如果 index.html 的作者想要显示 smiley.gif，则以下做法是错误的：

```html
<img src="images/smiley.gif" alt="smiley face" />
```

问题在于前导 / 字符。浏览器在网站根目录的 images 子目录中查找文件 smiley.gif。浏览器尝试加载的路径是：

```
http://www.example.com/images/smiley.gif
```

如果浏览器无法获取图像文件，它将改为显示其 alt 文本，或者如果没有 alt 文本，则显示一个 X 图标。当你看到这种情况时，在浏览器中右键单击它并选择“查看图像”或“属性”，如图 2.3 所示。从那里你可以看到图像的完整 URL。以下是开发者意图的代码：

```html
<img src="images/smiley.gif" alt="smiley face" />
```

![](img/b9238616310716971170a44e5b96fc70_41_1.png)

### 图 2.3 Firefox 中的图像元素属性

## 链接 (a)

| 元素 | a |
| :--- | :--- |
| 描述 | 锚或链接（内联） |
| 语法 | `<a href="URL">content</a>` |

超链接（或简称链接）是一个网页到另一个网页的单向连接。链接是 Web 最简单但最关键的方面之一，因为链接允许用户在相关页面之间导航。a 元素（“anchor”的缩写）是 HTML 最重要、最常用的元素之一，用于指定指向另一个页面的链接。示例 2.11 显示了链接的代码。

```html
<p>
<a href="http://www.imdb.com/">IMDB</a> is
a great resource to find out information about movies.
</p>
```

IMDB 是查找电影信息的绝佳资源。

### 示例 2.11 链接

href 属性中指定的 URL（在上述代码中为 http://www.imdb.com/）称为链接的目标。如果单击链接，浏览器将导航到此目标网页。当鼠标悬停在链接上时，浏览器会在其底部状态栏中显示链接的目标 URL。就像图像的 src 属性一样，href 值可以是绝对 URL 或相对 URL。

| 名称 | 值 | 描述 |
| :--- | :--- | :--- |
| href | URL | 链接的目标 URL |

### 表 2.3 常用的 a 属性

a 元素内部的内容（上述中的 "IMDB"）是将在页面上显示的内容。默认情况下，浏览器会用下划线和不同的颜色（例如蓝色或紫色）显示链接文本。当用户将鼠标悬停在链接上时，浏览器还会将鼠标光标更改为手形。

图像也可以用作链接。为此，请将 img 元素放在 a 元素内部。示例 2.12 演示了这一点。

```html
<p>
<a href="http://www.imdb.com/">
<img src="http://i.imdb.com/images/nb15/logo2.gif" alt="IMDB logo" />
</a>
is a great resource to find information about movies.
</p>
```

![](img/b9238616310716971170a44e5b96fc70_42_0.png)

是查找电影信息的绝佳资源

### 示例 2.12 作为链接的图像

为了在图像上指示链接，许多浏览器（尽管不包括 Apple 的 Safari）会在其周围放置彩色边框，并在悬停时将鼠标光标更改为手形。如果你不喜欢边框，我们将在下一章学习如何删除它。

### 不要当菜鸟
选择描述性的链接文本

![](img/b9238616310716971170a44e5b96fc70_43_0.png)

许多网页都有带有非描述性文本的链接，例如“单击此处查看您的课程表”，其中单词“here”是链接。这是糟糕的 Web 设计。更好的设计是使用描述所链接页面的链接文本，例如，“请在 3 月 15 日之前查看您的课程表。”更好的做法是将重要的链接文本放在前面，例如，“课程表”（请在 3 月 15 日之前查看您的课程表！）"

这不仅更易于阅读，而且让用户一目了然地知道链接指向哪里，还能让搜索引擎更容易理解网页。如果 Google 之类的搜索引擎检查您的网站，它会看到该链接指向关于课程表的页面。这将使 Google 的算法更有可能在“课程表”查询的搜索结果中将您的链接排得更高。谁不想要更高的 Google 排名呢？

## 换行 (br)

| 元素 | br |
| 描述 | 换行（内联） |
| 语法 | <br /> |

正如我们在 p 元素部分所见，浏览器会忽略大多数元素中的换行符。你可以通过在元素内容中放置 br 标签来强制换行。这是另一个空标签的示例，因此它写作 <br />。示例 2.13 演示了 br 元素的用法及其生成的输出。请注意，即使该行源代码后面还有更多文本，br 标签也会结束一行，如段落代码中的第二行所示。

```html
<p>
Remember compliments you receive. <br />
Forget the insults. <br /> If you succeed
in doing this, tell me how.
</p>
```

记住你收到的赞美。
忘记侮辱。
如果你做到了这一点，告诉我怎么做到的。

### 示例 2.13 手动换行

### 不要当菜鸟
换行 ≠ 段落分隔

![](img/b9238616310716971170a44e5b96fc70_43_1.png)

一些程序员每当想在页面文本中换行时就滥用 br 标签。这是 br 标签的误用。手动换行并不是在段落中换行所必需的；浏览器会为你自动完成。此外，不要仅仅因为想在两段内容之间创建垂直空白空间就使用换行。示例 2.14 演示了这种不可取的技术，示例 2.15 显示了相同代码的更好版本。

```html
<p>
This is the first paragraph of my essay <br />
<br />
and this is the second paragraph, boy is it interesting <br />
<br />
and here is yet another paragraph,
probably the 3rd but I lost count
</p>
```

### 示例 2.14 滥用 br 标签

```html
<p>This is the first paragraph of my essay</p>
<p>and this is the second paragraph, boy is it interesting</p>
<p>
and here is yet another paragraph,
probably the 3rd but I lost count
</p>
```

### 示例 2.15 使用 p 标签修正的文本

这里有一个简单的经验法则：如果你连续放置两个 br 元素，你可能使用了不良样式。相反，将文本部分分离到独立的块级元素中，例如段落。我们将在第 4 章学习如何设置元素的边距，以在段落之间放置任意空白空间。

## 强调 (em, strong)

| 元素 | em | strong |
|---|---|---|
| 描述 | 强调（内联） | 强强调（内联） |
| 语法 | `<em>content</em>` | `<strong>...</strong>` |

em 和 strong 元素指定应强调的内容。默认情况下，浏览器通过将 em 元素的内容斜体化、将 strong 元素的内容加粗来显示它们。示例 2.16 演示了这两个元素。

```html
<p>
HTML is <em>really</em>, <strong>REALLY</strong> fun!
</p>
```

HTML 真的，非常有趣！

### 示例 2.16 强调

可能会诱人地将 em 视为“斜体”标签，将 strong 视为“粗体”标签，因为它们通常以这种方式显示。但重要的是要强调，标签不仅仅用于指示格式；它们用于指定内容的语义（含义）。em 和 strong 标签表明其内容应以某种方式由浏览器强调。浏览器可能会选择通过更改其颜色或增大文本大小来强调它们，而不是通过

