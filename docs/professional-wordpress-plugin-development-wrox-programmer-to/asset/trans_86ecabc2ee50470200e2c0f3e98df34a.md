

## 插件许可证

在插件头部注释块下方，最好包含您插件的许可证。
这并不是插件正常运行的必要条件，但每当您向公众发布代码时，
最好随代码一起附上许可证。这能让用户清楚了解您的
插件是如何授权的以及他们如何使用您的代码。第 17 章“推广您的插件”将介绍
此主题。

WordPress 根据 GNU 通用公共许可证（GPL）软件许可证授权，因此
任何分发的 WordPress 插件都应与 GPL 兼容。以下是一个标准 GPL 许可证注释块的示例：

![](img/faa0d738571cb7845db4182d73d9a51c_36_0.png)

```
<?php
/*
 * Copyright YEAR PLUGIN_AUTHOR_NAME <email : PLUGIN AUTHOR EMAIL>

This program is free software; you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation; either version 2 of the license, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program; if not, write to the Free Software
Foundation, Inc., 51 Franklin St, Fifth Floor, Boston, MA  02110-1301  USA
*/
?>
```

代码片段 license-example.php

只需在上述许可证代码中填写年份、插件作者姓名和电子邮件。现在将
许可证代码放在插件标题下方。通过包含此软件许可证，您的插件将
根据 GPL 授权。

## 确定路径

在插件中，您通常需要确定文件和文件夹路径。例如，您可能想要
显示插件文件夹中的一张图片。一般来说，在插件中硬编码目录路径不是个好主意。WordPress 可以配置为以百万种不同的
方式运行，因此假设您知道正确的目录路径是一个错误。本节将探讨
在 WordPress 插件中确定文件和文件夹路径的正确方法。

## 插件路径

在任何插件中，引用 WordPress 安装中的文件和文件夹都是一项常见任务。您
可以通过两种方式在代码中引用文件：使用本地服务器路径或使用标准 URL。
可以将本地服务器路径视为计算机上的目录路径。每当需要包含服务器上本地的内容时，通常会使用本地服务器路径。URL 通常用于链接到服务器外部的内容，但这并不意味着您不能使用 URL 路径链接到图片等内容。

WordPress 具有将 wp-content 目录移动到不同位置的功能。因此，您不应该在 WordPress 中硬编码目录路径，而应使用可用函数来确定正确路径。

### 本地路径

插件开发中一个常见的问题是：确定插件文件本地路径的正确方法是什么？要确定插件的本地路径，您需要使用 plugin_dir_path() 函数。plugin_dir_path() 函数从其文件名中提取相对于插件目录的物理位置。

```
<?php plugin_dir_path( $file ); ?>
```

现在看一个如何确定插件文件夹本地路径的示例：

```
<?php
echo plugin_dir_path( __FILE__ );
?>
```

您可以看到，将 __FILE__ PHP 常量传递给 plugin_dir_path() 函数。这会生成插件目录的完整本地服务器路径：

```
/public_html/wp-content/plugins/my-custom-plugin/
```

如果您需要获取插件目录中子目录内文件的本地路径怎么办？您也可以使用 plugin_dir_path() 函数，并结合要引用的子目录和文件：

```
<?php
echo plugin_dir_path( __FILE__ ) . 'js/scripts.js';
?>
```

此代码将生成以下结果：

```
/public_html/wp-content/plugins/my-custom-plugin/js/scripts.js
```

如您所见，此函数在开发稳健的 WordPress 插件中将发挥关键作用。使用正确的方法访问插件文件和目录可以确保与所有 WordPress 安装的最大兼容性，无论其定制程度如何。

### URL 路径

WordPress 还提供可帮助确定 URL 的函数。以下是这些函数的列表：

- `plugins_url()` — 完整的插件目录 URL（例如，http://example.com/wp-content/plugins）
- `includes_url()` — 完整的 includes 目录 URL（例如，http://example.com/wp-includes）
- `content_url()` — 完整的内容目录 URL（例如，http://example.com/wp-content）
- `admin_url()` — 完整的管理员 URL（例如，http://example.com/wp-admin/）
- `site_url()` — 当前站点的站点 URL（例如，http://example.com）
- `home_url()` — 当前站点的主页 URL（例如，http://example.com）

`site_url()` 和 `home_url()` 函数相似，在工作原理上容易造成混淆。`site_url()` 函数检索数据库中 wp_options 表中 siteurl 值所设置的值。这是指向 WordPress 核心文件的 URL。如果您的核心文件存在于 Web 服务器上的 /wordpress 子目录中，则该值将是 http://example.com/wordpress。

`home_url()` 函数检索 wp_options 表中 home 的值。这是您希望人们访问以查看您的 WordPress 网站的地址。如果您的 WordPress 核心文件存在于 /wordpress 中，但您希望网站 URL 为 http://example.com，则 home 值应为 http://example.com。

在 WordPress 中构建插件时，`plugins_url()` 函数将成为您最好的朋友之一。此函数可以帮助您轻松确定插件目录中任何文件的完整 URL。

```
<?php plugins_url( $path, $plugin ); ?>
```

### 参数：

- `$path` - (string) (可选) — 相对于插件 URL 的路径
- `$plugin` - (string) (可选) — 您希望相对于的插件文件（即，传入 `__FILE__`）

例如，假设您想引用一个图像文件作为插件中的图标。您可以使用以下示例轻松实现此目的：

```
<?php
echo '<img src="' . plugins_url( 'images/icon.png', __FILE__ ) . '">';
?>
```

您传递给函数的第一个参数值是要包含的图像文件的相对路径。第二个参数是您希望相对于的插件文件，在此示例中，您可以直接传入 PHP 常量 __FILE__。上述代码将生成以下 HTML img 标签：

```
<img src="http://example.com/wp-content/plugins/my-custom-plugin/images/icon.png">
```

使用 plugins_url() 函数确定插件 URL 的一些优势如下：

- 支持 mu-plugins 插件目录。
- 自动检测 SSL，因此如果在 WordPress 中启用了 SSL，返回的 URL 将包含 https。
- 使用 WP_PLUGIN_URL 常量，这意味着即使用户将插件移动到自定义位置，它也能检测到插件的位置。
- 使用 WPMU_PLUGIN_URL 常量支持多站点。

## 激活/停用函数

WordPress 提供了一些您在开发的所有插件中都可以使用的常用函数。本节介绍激活和停用函数。

### 插件激活函数

插件激活函数在（您猜对了）WordPress 中激活插件时触发。此函数称为 register_activation_hook()。使用此函数是为插件设置一些默认选项的好方法。它还可以验证 WordPress 版本是否与您的插件兼容。该函数接受两个参数，如下所示：

```
<?php register_activation_hook( $file, $function ); ?>
```

### 参数：

- $file - (string) (必需) — 主插件文件的路径
- $function - (string) (必需) — 插件激活时要执行的函数

现在看这个函数的实际示例：

```
<?php
register_activation_hook( __FILE__, 'boj_myplugin_install' );

function boj_myplugin_install() {
    //do cool activation stuff
}
?>
```

您传递给函数的第一个参数是使用 __FILE__ 常量的文件路径。这是一个 PHP 常量，始终包含调用它的文件的绝对路径。第二个参数是您希望在插件激活时调用的唯一函数。

