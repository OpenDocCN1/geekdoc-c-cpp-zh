
此外，有几个HTML字符必须使用字符实体，以便它们在网页上正确显示且不会被浏览器解释。这些包括：

- 空格（HTML中空格组会被折叠）
- 小于号（开始一个HTML标签）
- 大于号（结束一个HTML标签）
- 和号（开始一个字符实体）

指定字符实体引用有两种方式：使用实体名称或实体编号。实体名称使用以下语法：

```
&EntityName;
```

实体编号使用以下语法：

```
&#UnicodeNumber;
```

字符实体引用区分大小写。表2.6列出了一些最常用的实体。在互联网上有许多完整的字符实体引用列表。本章的参考资料部分链接到其中一个列表。

示例2.29展示了一个HTML片段，它使用多个字符实体来编码页面上要显示的一段HTML代码。

### 表2.6 常用字符实体引用

| 字符 | 描述 | 实体名称/# |
| :--- | :--- | :--- |
| & | 和号 | &amp; |
| < | 小于号 | &lt; |
| > | 大于号 | &gt; |
| " | 引号 | &quot; |
| © | 版权符号 | &copy; |
| ° | 度数符号 | &deg; |
| | 不间断空格 | &nbsp; |
| ♥ | 心形符号 | &hearts; |
| ¿ | 问叹号 | &#8253; |

### 示例2.29 字符实体引用

```
<p>
To search for a popular name, use this HTML code: <br />
&lt;a href=&quot;http://www.google.com/search?q=jessica &quot; &amp;ie=utf-8&quot;&gt;Search for Jessica&lt;/a&gt;
</p>
```

要搜索一个常用名称，请使用以下HTML代码：

```
<a href="http://google.com/search?q=jessica&ie=utf-8">Search for Jessica</a>
```

### 计算机代码（code）

| 元素 | code |
|---|---|
| 描述 | 计算机代码（内联） |
| 语法 | `<code>content</code>` |

code元素是一个内联元素，用于指定一小段文本为计算机代码，例如一段Java或C语言代码、HTML元素名称或文件名。默认情况下，浏览器以等宽字体（所有字母宽度相同的字体）显示code元素的内容。code元素是内联元素，因此应包含在块级元素中。示例2.30演示了code元素。

```
<p>
The <code>System.out.println</code> method produces
console output in a Java program.
</p>
```

System.out.println方法在Java程序中生成控制台输出

### 示例2.30 计算机代码

与其他元素一样，code元素内部的空白会被折叠为一个空格。因此，code元素仅适用于短代码片段，而不适用于空白有意义的长多行源代码。

### 预格式化文本（pre）

| 元素 | pre |
|---|---|
| 描述 | 预格式化文本（块） |
| 语法 | `<pre>
content
</pre>` |

我们已经多次看到，浏览器会将元素内容中任何跨度的空白折叠为一个空格。这通常有助于页面的可读性，但涉及计算机编程、诗歌、ASCII艺术及其他主题的页面通常需要显示精确空白有意义的预格式化文本。例如，当浏览器显示示例2.31中的诗歌时，空白会被压平，这可能不是诗人所想要的。

```
<p>
Roses are red
Violets are blue
All my base
Are belong to you
</p>
```

玫瑰是红色的 紫罗兰是蓝色的 我的基地 都属于你

### 示例2.31 被压平的空白

pre元素是一个块级元素，与其他元素不同，它会完全按原样保留内容中的所有空白。对于字符间间距有意义的任何内容，都应使用pre块。默认情况下，在呈现pre元素内容时，浏览器保留所有空白，以等宽字体呈现文本，并禁用自动换行。pre元素中的文本可能会超出页面右侧边缘，从而需要出现水平滚动条。

```
<pre>
Check out this cool <em>ASCII peace sign</em>:
   .         .
    \       /
     \     /
      \   /
       \ /
        V
</pre>
```

看看这个酷炫的ASCII和平标志：

![](img/b9238616310716971170a44e5b96fc70_57_0.png)

### 示例2.32 预格式化文本

示例2.32演示了pre元素。请注意，文本"ASCII peace sign"是斜体。虽然pre元素的内容是按原样呈现的，但内容仍被解释为HTML。pre块可以包含锚点、强调和图片等内联元素。

### 样式建议

![](img/b9238616310716971170a44e5b96fc70_57_1.png)

如果需要在网页中显示大量源代码示例，pre元素从外观角度通常能满足你的需求。pre元素中的文本以等宽字体显示，并保留空白。但有眼光的网页开发者在显示源代码时，不仅使用pre元素，还在其中嵌套code元素，如示例2.33所示。

```
<pre><code>
public static void main(String[] args) {
    System.out.println("Hello, world!");
}
</code></pre>
```

### 示例2.33 同时使用pre和code

从视觉角度来看，code元素完全没有必要，也不会改变pre块中源代码的外观。但是，在那里放置code标签为内容提供了更多语义含义。它不仅仅是任意预格式化文本，而是源代码。

有人可能会争辩：“如果没有它看起来也很好，为什么要在pre内部使用code元素？”答案再次是，我们选择标签不仅仅基于它们在浏览器中的外观。我们选择它们是为了给内容赋予正确的语义含义，然后再考虑外观。内部code元素的另一个原因是，我们可以为页面上的所有源代码应用样式，而该样式不会影响页面中包含非源代码内容的其他pre块。

## 2.2.5 几种杂项元素

| 元素 | sup, sub | abbr |
|---|---|---|
| 描述 | 上标，下标（内联） | 缩写（内联） |
| 语法 | `<sup>content</sup>/<sub>content</sub>` | `<abbr title="long">short</abbr>` |

我们还想展示几个最后的内联元素，它们不太适合放入其他任何部分。sup和sub元素分别指定其文本应为上标（升高）或下标（降低），这对于数学和科学方程很有用。

abbr元素指定一个缩写。缩写形式成为<abbr>和</abbr>标签之间的内容，全称作为title属性放在开始标签中。缩写默认会带有虚线下划线，当用户将鼠标悬停在缩写上时，其全称会作为工具提示出现。

示例2.34演示了所有这些元素的用法，以及当用户将鼠标悬停在缩写PEMDAS上时它们在浏览器中的外观。

```
<p>
Don't forget to use the helpful acronym
<abbr title="Please Excuse My Dear Aunt Sally">PEMDAS</abbr>
to remember Java operator precedence!
</p>
```

```
<p>
The displacement of a body in motion is given by:
x<sub>t</sub> = v<sub>0</sub>t + .5at<sup>2</sup>
</p>
```

![](img/b9238616310716971170a44e5b96fc70_58_0.png)

### 示例2.34 缩写、下标和上标

## 2.2.6 音频和视频

| 元素 | audio | video |
|---|---|---|
| 描述 | 音频文件播放（块） | 视频文件播放（块） |
| 语法 | `<audio src="URL"> text </audio>` | `<video width="width" height="height" src="URL"> text </video>` |

HTML5引入了两个名为audio和video的有用标签，以便更轻松地在网页中嵌入音频或视频资源。（在HTML5之前，此类内容是使用另一个名为object的标签嵌入的，该标签正确使用起来要麻烦得多。）这些标签仅在支持HTML5的较新版本的网页浏览器中有效，如果在旧浏览器中使用则无效。

audio标签嵌入存储在外部文件中的音频片段，例如WAV录音。不同的浏览器支持不同的音频格式，但大多数浏览器应支持最常见的音频文件类型，例如WAV和MP3。如果你希望该片段带有播放按钮和进度条
