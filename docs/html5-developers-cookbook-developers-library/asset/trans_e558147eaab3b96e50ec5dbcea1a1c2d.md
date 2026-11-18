

</footer>
</body>
</html>

现在你已经有了基本布局和代码，需要检查文档的大纲。之前的代码将给出以下大纲：

- 1. 大量新闻
  - a. 无标题导航
- 2. 头条文章
  - a. 这是我们最重要的文章
- 3. 体育新闻
  - a. 体育头条 1
  - b. 体育头条 2
  - c. 体育头条 3
- 4. 娱乐新闻
  - a. 娱乐头条 1
  - b. 娱乐头条 2
  - c. 娱乐头条 3
- 5. 极客新闻
  - a. 极客头条 1
  - b. 极客头条 2
  - c. 极客头条 3
- 6. 无标题边栏

这看起来很棒！footer 不是分节内容，不像 section、article、nav 和 aside，所以它不会出现在大纲中。nav 和 aside 没有标题，但这没关系。如果你愿意，可以给 aside 一个标题，不过外部产品广告真的需要标题吗？

## 高级配方：
使用所有新元素构建搜索结果页面

在清单 1.14 中，你将组合多个新的 HTML5 元素来创建搜索结果页面的结构（图 1.14）。请记住，此配方没有 CSS，只有 HTML。

- 网页
- 图片
- 视频
- 地图

## 搜索公司名称

搜索 高级搜索

- 细化搜索
- 全部
- 新闻
- 更多
- 网页
- 英国页面
- 你所在地区的页面
- 任意时间
- 最新
- 过去 2 天
- 更多搜索工具

## “test”的结果

约 1,410,000,000 个结果（0.21 秒）

## 第一个结果

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas. Vestibulum tortor quam, feugiat vitae, ultricies eget, tempor sit amet, ante. Donec eu libero sit amet quam egestas semper. Aenean ultricies mi vitae est. Mauris placerat eleifend leo.
- 新闻
- 购物
- 图片
- 体育
- 商业
- 娱乐
- 来自 pretendwebsite.com 的更多结果

## 第二个结果

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.
www.pretendwebsite.com - 缓存

## 第三个结果

Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.
www.pretendwebsite.com - 缓存

## 与 "Test" 相关的搜索

- 另一个网站
- 另一个网站
- 另一个网站
- 另一个网站

- 1
- 2
- 3
- 4
- 5
- 6

搜索 高级搜索

- 条款和条件
- 隐私政策

### 图 1.14 搜索结果页面

### 清单 1.14 组合元素构建搜索结果页面

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Search</title>
</head>
<body>
<nav>
<ul>
<li><a href="#">Web</a></li>
<li><a href="#">Images</a></li>
<li><a href="#">Videos</a></li>
<li><a href="#">Maps</a></li>
<li>... etc ...</li>
</ul>
</nav>
<header>
<h1>Search company name</h1>
</header>
<form>
<fieldset>
<legend>Search</legend>
<label for="search-input">Search</label>
<input type="search" id="searchinput" name="searchinput" />
<input type="submit" value="Search" />
<a href="#">Advanced search</a>
</fieldset>
</form>
<nav>
<h2>Refine search</h2>
<ul>
<li><a href="#">Everything</a></li>
<li><a href="#">News</a></li>
<li><a href="#">More</a></li>
</ul>
<h3>The web</h3>
<ul>
<li><a href="#">Pages from the UK</a></li>
<li><a href="#">Pages from your area</a></li>
</ul>
</nav>
<nav>
<h3>Any time?</h3>
<ul>
<li><a href="#">Latest</a></li>
<li><a href="#">Past 2 days</a></li>
<li><a href="#">More search tools</a></li>
</ul>
</nav>
<section>
<header>
<h1>Results for "test"</h1>
<p>About 1,410,000,000 results (0.21 seconds)</p>
</header>
<article>
<header>
<h1><a href="#">First result</a></h1>
</header>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.</p>
<footer>
<p>www.pretendwebsite.com - <a href="#">Cached</a></p>
<ul>
<li><a href="#">News</a></li>
<li><a href="#">Shopping</a></li>
<li><a href="#">Images</a></li>
<li><a href="#">Sport</a></li>
<li><a href="#">Business</a></li>
<li><a href="#">Entertainment</a></li>
<li><a href="#">More results from pretendwebsite.com</a></li>
</ul>
</footer>
</article>
<article>
<header>
<h1><a href="#">Second result</a></h1>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.</p>
<footer>
<p>www.pretendwebsite2.com - <a href="#">Cached</a></p>
</footer>
</article>
<article>
<header>
<h1><a href="#">Third result</a></h1>
<p>Pellentesque habitant morbi tristique senectus et netus et malesuada fames ac turpis egestas.</p>
<footer>
<p>www.pretendwebsite3.com - <a href="#">Cached</a></p>
</footer>
</article>
<!-- and so on... -->
<aside>
<nav>
<h2>Searches related to "Test"</h2>
<ul>
<li><a href="#">Another <strong>site</strong></a></li>
<li><a href="#">Another <strong>site</strong></a></li>
<li><a href="#">Another <strong>site</strong></a></li>
<li><a href="#">Another <strong>site</strong></a></li>
<!-- etc -->
</ul>
</nav>
</aside>
</section>
<nav>
<ul>
<li class="currentpage">1</li>
<li><a href="#">2</a></li>
<li><a href="#">3</a></li>
<li><a href="#">4</a></li>
<li><a href="#">5</a></li>
<li><a href="#">6</a></li>
<li><!-- and so on... --></li>
</ul>
</nav>
<form>
<fieldset>
<legend>Search</legend>
<label for="searchinput">Search:</label>
<input type="search" id="searchinput" name="searchinput" />
<input type="submit" />
<a href="#">Advanced search</a>
</fieldset>
</form>
<footer>
<ul>
<li><a href="#">Terms and conditions</a></li>
<li><a href="#">Privacy policy</a></li>
<li><!-- etc --></li>
</ul>
</footer>
</body>
</html>
```

你可能对使用哪种标记有其他想法，这很棒；你应该考虑制作漂亮的 HTML。结果都位于带有标题 <h1>“test”的结果</h1> 的 section 中。之后，每个结果都在其自己的 article 中，每个都有 header 和 footer。搜索结果可以进一步细分，根据内容再次拆分为 sections 或 articles。代码底部的分页可以被视为“主要导航”（请记住 HTML5 规范的相关内容），因为分页功能对用户浏览搜索结果至关重要。

## 摘要

在本章中，你学习了在创建网页主结构时可以使用的 HTML5 中可用的新元素。从新的 doctype 以及调用 JavaScript 和 CSS 文件方式的变化开始，你随后使用了 header、hgroup、nav、footer、article、section 和 aside 来创建页面布局。然后，通过检查文档大纲，你验证了结构是否合理，并使用了正确的元素。

## 分组、文本级和重新定义的语义

在上一章中，你学习了几个新的 HTML5 元素。这些元素使你能够创建页面的主结构。在本章中，你将学习更多新的 HTML5 元素（即 figure、time、details 和 mark），以及一些已重新定义的元素（address、s、cite、ol、dl、small、b、strong、i、em、abbr 和 hr）。你还将了解新的块级链接和 WAI-ARIA。这些元素被称为分组或文本级元素，用于处理页面内容。

## 初学者配方：
使用 figure 和 figcaption 元素对图形和标题进行标记

figure 元素允许你包裹图像并为其提供描述。以前，你不得不使用 div 或类似元素，然后将文本添加到页面，这意味着图像和标题之间没有关联。但现在使用 figure，你可以使用 figcaption 将图像与标题关联起来。

此外，figure 不一定总是包含图像；它可以是代码段、表格数据、音频或视频。不过，通常 figure 用于图像；图 2.1 显示了一个示例。用于创建图 2.1 的代码在清单 2.1 中提供。

```
Listing 2.1 Image with Caption
<figure>
  <img alt="Bar chart" src="analytics.gif" />
  <figcaption>
    Website analytics for October 2010
  </figcaption>
</figure>
```

