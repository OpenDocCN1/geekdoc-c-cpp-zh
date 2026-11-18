
```
<li><a href="#*">&gt;Aenean ultricies mi vitae est&lt;/a&gt;&lt;/li&gt;
&lt;/ul&gt;
&lt;h2&gt;Read&lt;/h2&gt;
&lt;ul&gt;
&lt;li&gt;&lt;a href="#*"&gt;&gt;Pellentesque habitant&lt;/a&gt;&lt;/li&gt;
&lt;li&gt;&lt;a href="#*"&gt;&gt;Morbi tristique senectus&lt;/a&gt;&lt;/li&gt;
&lt;li&gt;&lt;a href="#*"&gt;&gt;Aenean ultricies mi vitae est&lt;/a&gt;&lt;/li&gt;
&lt;/ul&gt;
&lt;h2&gt;Watched/Listened&lt;/h2&gt;
&lt;ul&gt;
&lt;li&gt;&lt;a href="#*"&gt;&gt;Pellentesque habitant&lt;/a&gt;&lt;/li&gt;
&lt;li&gt;&lt;a href="#*"&gt;&gt;Morbi tristique senectus&lt;/a&gt;&lt;/li&gt;
&lt;li&gt;&lt;a href="#*"&gt;&gt;Aenean ultricies mi vitae est&lt;/a&gt;&lt;/li&gt;
&lt;/ul&gt;
&lt;/nav&gt;
```

请注意，nav 中有一个 h2 用于分隔链接组。在图 1.6 中，h2 标签可用作选项卡标题，因此当用户选择某个标题时，内容会切换（此效果可通过 JavaScript 实现）。标题元素并非总是必要，但应在可能时用于分隔和构建导航组。出于样式原因，您可能需要将前面的示例分成两个 nav 结构，这也是可以的。

使用 nav 元素可带来巨大的无障碍优势。屏幕阅读器等辅助技术将能够搜索并立即使用导航组，而无需等待它们出现在屏幕上。传统上，开发者会将“跳过”或“跳转”链接作为 HTML 文档中的第一个元素，它们通常链接到主导航或主内容。但是，使用 nav 元素意味着您很快就可以摒弃此类“跳过”菜单。唯一的问题是，目前辅助技术对 HTML5 元素的支持有限。不过，它们很快就会跟上。

- 共享 | 阅读 | 观看/收听
- Pellentesque habitant
- Morbi tristique senectus
- Aenean ultricies mi vitae est

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Vestibulum ante ipsum primis in faucibus orci luctus et ultrices posuere cubilia Curae; Donec velit neque, auctor sit amet aliquam vel, ullamcorper sit amet ligula. Aenean ultricies mi vitae est. Mauris placerat eleifend leo. Quisque sit amet et sapien ullamcorper pharetra. Vestibulum erat wisi, condimentum sed, commodo vitae, ornare sit amet, wisi. Aenean fermentum, elit eget tincidunt condimentum, eros ipsum rutrum orci, sagittis tempus lacus enim ac dui. Donec non enim in turpis pulvinar facilisis. Ut felis. Pretium dolor, neque eu cursus faucibus, tortor neque egestas augue, eu vulputate magna eros eu erat. Aliquam erat volutpat. Nam dui mi, tincidunt quis, accumsan porttitor, facilisis luctus, metus

图 1.6 侧边栏中分组导航的示例。“共享”、“阅读”和“观看/收听”各自位于一个 nav 中。

## 中级配方：使用新的 article 元素

article 元素和 section 元素（在下一节中讨论）可以说是两个最重要的新 HTML5 结构元素，但也是两个最令人困惑的元素。

article 元素是一个独立的内容块；它是可以独立存在且可重复使用的内容。考虑您在 RSS 源中看到的内容；该内容几乎总是单独的文章。您可以将它们从源中取出，它们本身就有意义。

HTML5 规范建议了 article 元素的一些用法示例，例如论坛帖子、杂志或报纸文章、博客条目或用户提交的评论。

### 列表 1.8 在 article 元素中标记新闻项目

```
<article>
  <header>
    <h1>HTML5 saves millions!</h1>
    <p>22nd October 2010</p>
  </header>
  <p>
    <strong>Pellentesque habitant morbi tristique</strong> senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor...
  </p>
  <h2>Another heading</h2>
  <ol>
    <li>Lorem ipsum dolor sit amet, consectetuer adipiscing elit.</li>
    <li>Aliquam tincidunt mauris eu risus.</li>
  </ol>
  <blockquote>
    <p>Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Vivamus magna. Cras in mi at felis aliquet congue. Ut a est eget ligula molestie gravida.</p>
  </blockquote>
  <h3>And another heading</h3>
  <ul>
    <li>Lorem ipsum dolor sit amet, consectetuer adipiscing elit.</li>
    <li>Aliquam tincidunt mauris eu risus.</li>
  </ul>
  <p>
    This article was published in the HTML5 Times on Sunday 22nd October, 2010, and was written by Tom Leadbetter.</p>
</article>
```

## HTML5 拯救了数百万！

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante. Donec eu libero sit amet quam egestas semper. Aenean ultricies mi vitae est. Mauris placerat eleifend leo. Quisque sit amet est et sapien ullamcorper pharetra. Vestibulum erat wisi, condimentum sed, commodo vitae, ornare sit amet, wisi. Aenean fermentum, elit eget tincidunt condimentum, eros ipsum rutrum orci, sagittis tempus lacus enim ac dui. Donec non enim in turpis pulvinar facilisis. Ut felis.

### 标题级别 2

- 1. Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
- 2. Aliquam tincidunt mauris eu risus.

Lorem ipsum dolor sit amet, consectetuer adipiscing elit. Vivamus magna. Cras in mi at felis aliquet congue. Ut a est eget ligula molestie gravida. Curabitur massa. Donec eleifend, libero at sagittis mollis, tellus est malesuada tellus, at luctus turpis elit sit amet quam. Vivamus pretium ornare est.

#### 标题级别 3

- Lorem ipsum dolor sit amet, consectetuer adipiscing elit.
- Aliquam tincidunt mauris eu risus.

本文于 2010 年 10 月 22 日星期日在 HTML5 Times 上发表，作者为 Tom Leadbetter。

图 1.7 带有内容的基本 article 元素（未应用样式）

此博客/新闻条目是一篇文章，因为它是一段独立的内容。它会出现在 syndication（即 RSS 源）中吗？会！它本身有意义吗？有意义！那么它就是一篇文章。

如您在后续章节中将发现，您可以在 article 中嵌套 section，也可以在 section 中嵌套 article。

HTML5 规范指出 article 是一个“独立的内容项目”，并且它甚至表示博客评论可以是文章。

## 中级配方：使用 section 元素对内容进行分组

section 元素是内容区域或页面区域，几乎总是需要一个标题。它可用于对整个内容部分进行分组，并在需要时进一步细分为更多 section。它不应作为用于样式目的的通用包装器使用。section 可以包含 article 元素，而 article 元素的内容可以拆分为多个 section。因此，如您在 article 元素中所见，您需要考虑何时使用 article 或 section。列表 1.9 是使用 section 的示例，如图 1.8 所示。

### 大量新闻

![](img/cb29a75fb3c38f9caf4e6aa4d9216b2c_43_0.png)

图 1.8 带有高亮 section 的基本新闻页面（未应用样式）

### 列表 1.9 使用 section 为不同类型的新闻创建基本新闻页面

```
<h1>Loads News</h1>
<section>
<h1>Sports News</h1>
<p>We'll put sports news here.</p>
</section>
<section>
<h1>Entertainment News</h1>
<p>Entertainment news will go here.</p>
</section>
<section>
<h1>Nerdy News</h1>
<p>News for nerds will go in this section of the page.</p>
</section>
```

在图 1.8 中，每个 section 都有自己的标题，且每个 section 都与其他 section 完全分离。如果页面上有其他内容，您可以将它们全部包装在一个 section 中，并为其指定标题“我们提供的新闻类型”：

```
<section>
<h1>Types of news we do</h1>
<section>
<h1>Entertainment News</h1>
<p>Entertainment news will go here.</p>
</section>
...
</section>
```
