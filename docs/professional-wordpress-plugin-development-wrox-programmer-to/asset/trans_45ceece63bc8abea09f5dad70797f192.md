

## 14

## 重写 API

### 本章内容

- 理解 URL 重写的概念
- 在插件中创建重写规则
- 创建完整的新永久链接结构
- 将非 WordPress 页面与相同的 URL 布局集成
- 生成自定义 Feed

重写 API 常被认为是 WordPress 中最棘手的领域之一，并且无疑是 Web 上文档最少的领域之一。本章首先介绍 URL 重写的背景信息，然后解释如何在 WordPress 中实现，最后展示可以利用重写 API 的真实客户场景。

### 为何重写 URL

动态网站使用从查询字符串参数生成内容的 URL。这些 URL 通常被重写，以使其看起来像带有子目录层次结构的网站上的静态页面 URL。例如，wiki 页面的 URL 可能是 http://example.com/index.php?title=Rewrite_URL，但实际上被重写为 http://example.com/Rewrite_URL。对这个更漂亮的 URL 的请求会被 Web 服务器透明地重写为前一个 URL。

本入门章节将让您熟悉“美观永久链接”（在 Web 应用中有时也称为“花哨 URL”）的概念，以及 URL 重写，总体上和在 WordPress 中特别是如此。

### 永久链接原则

Web 应用程序和网站可能有两种完全不同的受众：人类读者和搜索引擎。在线资源既应对搜索引擎友好，也应对用户友好。

### 搜索引擎友好

假设您为客户编写了一个完整的在线商店，包含各种产品和类别。从程序员的角度来看，网站的每个 URL 都类似于 http://example.com/shop.php?action=display&category=12&subcat=4。这个 URL 容易映射到变量，然后通常可以从数据库获取信息或执行操作。

该 URL 的问题是搜索引擎可能会将其索引，或者只索引 http://example.com/shop.php，而后者可能甚至无法返回任何可理解的内容。

### 用户友好

作为人类用户，您希望 URL 易于理解，并且如果可能的话，易于记忆。例如，考虑两个实际显示同一产品页面的 URL：

- example.com/shop.php?action=display&category=123&subcat=7&product_id=43
- example.com/shop/liquor/whisky/lagavulin/

第一个 URL 很长且晦涩难懂，而第二个则更短且自解释。

即使 URL 不像第一个那样晦涩，具有类似目录的结构也会使其更容易理解。例如，以下两个 URL 将指向 WordPress 驱动网站上的同一页面：

- http://example.com/index.php?year=2011&paged=6
- http://example.com/2011/page/6/

### Apache 的 mod_rewrite

Web 服务器开发人员设想了重写 URL 的方法，从对程序员方便的东西（shop.php?product=43）到对用户和搜索引擎友好的东西（/buy/ardberg/）。本节重点介绍如何使用 Apache Web 服务器实现此功能，但其他 Web 服务器软件（Lighttpd、Nginx、IIS 等）都有类似的技术。

Apache 中用于永久链接的关键模块是 mod_rewrite，这是一个允许定义通常在 .htaccess 文件中找到的重写规则的模块。经典的重写规则包含以下代码块：

```
<IfModule mod_rewrite.c>
RewriteEngine on
RewriteRule [ pattern ] [ substitution ] [ optional flag(s) ]
</IfModule>
```

pattern 和 substitution 参数可以使用正则表达式。例如，考虑以下重写规则：

```
RewriteRule /buy/([^/]+)/ /shop.php?product=$1 [L]
```

现在，当客户端请求以 /buy/ 开头，后跟多次出现的非斜杠字符（[^/]+），然后是斜杠的 URL 时，Web 服务器会在内部将请求重定向到 /shop.php，并将 pattern 括号内捕获的值作为 product 参数传递。

如果您想了解更多关于非 WordPress 环境中 mod_rewrite 和 URL 重写的信息，可以在 http://articles.sitepoint.com/article/guide-url-rewriting 阅读一份详尽的指南。

### WordPress 中的 URL 重写

典型的 WordPress URL，例如 /2011/03/hello-world/，与 Web 服务器上的实际物理路径不匹配。（“03”目录中没有“hello-world”目录，而“03”目录又在“2011”文件夹中。）因此，在某个时点，该 URL 被重写了。

![](img/faa0d738571cb7845db4182d73d9a51c_425_0.png)

安装时，WordPress 在其根目录中创建一个包含以下块的 .htaccess 文件：

```
<IfModule mod_rewrite.c>
RewriteEngine On
RewriteBase /
RewriteRule ^index\.php$ - [L]
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteRule . /index.php [L]
</IfModule>
```

这个 mod_rewrite 指令包含一个条件重写规则，它告诉 Web 服务器以下内容：

- 1. 如果请求是 index.php，则重定向到此文件，不要尝试匹配任何其他重写规则。（[L] 标志代表 Last。）
- 2. 如果请求不是文件（%{REQUEST_FILENAME} !-f）...
- 3. ... 并且如果请求不是目录（%{REQUEST_FILENAME} !-d）...
- 4. ... 那么将 URL 重写为 index.php，不要尝试应用另一个重写规则。

这个 .htaccess 指令将诸如 /2011/page/6/ 之类的请求重定向到 /index.php。这意味着 WordPress 网站前端区域的几乎所有请求都在内部重定向到 index.php，然后 index.php 必须猜测如何解释请求。重写 API 登场了。

## WordPress 如何处理查询

您现在知道，当访问者加载 WordPress 驱动的页面时，实际加载的文件是 `index.php`。例如，如果您请求 `http://example.com/2011/03/hello-world/`，WordPress 会在内部将此 URL 重定向到 `http://example.com/index.php?p=1`，并最终从数据库中获取 ID 为 1 的文章的数据。从 URL 到 MySQL 查询的转换是如何完成的？

以下部分解释了当 Web 服务器显示 WordPress 驱动的页面时发生了什么“魔法”，以及插件如何干预此过程。

### 查询过程概述

您需要了解 WordPress 内事件发生的时间和方式，因为这可以突出显示插件可以干预过程的部分。您现在可以剖析页面请求时的事件流，并确定包含哪些文件以及调用哪些函数：

- 1. 根据 `.htaccess` 重写规则，加载根 `index.php` 文件，并加载文件 `wp-blog-header.php`。
- 2. 此文件加载 `wp-load.php`，它搜索并包含 `wp-config.php`，而 `wp-config.php` 又会加载 `wp-settings.php`，后者包含函数文件、活动插件，然后是可插拔函数。
- 3. 实例化两个新对象：`$wp_query` 和 `$wp_rewrite`。您将在后面了解它们。
- 4. 加载一些其他文件，例如翻译文件和主题的函数文件。

> 如果您还没有这样做，请阅读 `wp-settings.php` 的源代码：此文件解释了初始事件的流程，您在第一章“插件简介”中已读过其概述。

WordPress 现在已完全加载，插件可以开始交互，但它仍然不知道要显示什么以及请求了哪个页面。回到 `wp-blog-header.php`：加载所有内容后，此文件调用函数 `wp()`，这启动了“魔法”——函数 `WP::parse_request()`。

来自 `wp` 类（位于 `wp-includes/classes.php`）的函数 `parse_request()` 准备 WordPress 理解页面请求所需的一切：

- 5. 此函数获取所有已注册重写规则的列表。正如之前用 `mod_rewrite` 解释的那样，它由 pattern → replacement 对列表组成，用于告诉 WordPress `category/tutorials/page/2` 实际上意味着 `index.php?category_name=tutorials&paged=2`。
- 6. 该函数遍历每个重写规则，将其与请求的 URL 进行比较，并尝试找到匹配项。如果最终未找到匹配项，则这是一个 404 错误。

此时，如果页面不是 404 错误，WordPress 现在有一个带有查询变量占位符的永久链接转换模式，例如 `index.php?category_name=<string>&paged=<number>`。它现在需要获取这些查询变量的值。

