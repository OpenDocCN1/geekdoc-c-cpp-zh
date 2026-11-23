

每个标题都比前一个略小，如图 4-10 所示。请注意未定义 <h1> 标签。<h1> 标签保留用于显示在管理仪表板顶部的网站名称。因此，您应始终对主标题使用 <h2> 标签。

![](img/faa0d738571cb7845db4182d73d9a51c_112_0.png)

## 图标

WordPress 为每个部分标题提供了多种不同的图标。这些图标也可用于您的插件。例如，仪表板标题图标是一个房屋 div。

```html
<div id="icon-index" class="icon32"></div>
<div id="icon-edit" class="icon32"></div>
<div id="icon-upload" class="icon32"></div>
<div id="icon-link-manager" class="icon32"></div>
<div id="icon-edit-pages" class="icon32"></div>
<div id="icon-edit-comments" class="icon32"></div>
<div id="icon-themes" class="icon32"></div>
<div id="icon-plugins" class="icon32"></div>
<div id="icon-users" class="icon32"></div>
<div id="icon-tools" class="icon32"></div>
<div id="icon-options-general" class="icon32"></div>
```

这些 div 生成图 4-11 中显示的图标。

![](img/faa0d738571cb7845db4182d73d9a51c_112_1.png)

与其硬编码这些值，不如使用 WordPress 提供的名为 screen_icon() 的函数来生成图标 div。该函数接受一个参数，即您要加载的屏幕图标。

现在修改您的 boj_styling_settings() 函数以显示图标和标题。

```php
<?php
function boj_styling_settings() {
?>
<div class="wrap">
<?php screen_icon( 'plugins' ); ?>
<h2>My Plugin</h2>
</div>
<?php
}
?>
```

现在您的插件有一个简洁的标题并使用了插件图标。

## 消息

当插件中发生操作（例如保存设置）时，向用户显示一条消息以验证更新是否成功非常重要。WordPress 提供了几种不同的样式来显示这些消息。

```php
<?php
function boj_styling_settings() {
?>
<div class="wrap">
<h2>My Plugin</h2>
<div id="message" class="updated">Settings saved successfully</div>
<div id="message" class="error">Error saving settings</div>
</div>
<?php
}
?>
```

这些样式将生成图 4-12 中显示的消息。

![](img/faa0d738571cb7845db4182d73d9a51c_113_0.png)

## 按钮

向表单添加按钮时，您可以利用多个类。首先使用的是 button-primary 和 button-secondary 类。这些类会对按钮进行样式设置，以匹配 WordPress UI。

```html
<p>
<input type="submit" name="Save" value="Save Options" />
<input type="submit" name="Save" value="Save Options" class="button-primary" />
</p>
<p>
<input type="submit" name="Secondary" value="Secondary Button" />
<input type="submit" name="Secondary" value="Secondary Button" class="button-secondary" />
</p>
```

此示例演示了未样式化的标准按钮与 WordPress 样式按钮的对比。如您所见，WordPress 样式的按钮看起来很熟悉并使用了正确的样式，如图 4-13 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_113_1.png)

您还可以使用 button-highlighted 类来强调特定按钮。

```html
<input type="submit" name="secondary" value="Secondary Button" class="button-secondary" />
<input type="submit" name="highlighted" value="Button Highlighted" class="button-highlighted" />
```

该按钮现在加粗且比普通的 Secondary 按钮更突出，如图 4-14 所示。如果您希望将用户注意力集中在某个按钮上，这很有用。

链接也可以通过使用适当的类来采用按钮形式。

```html
<a href="#" class="button-secondary">Search</a>
<a href="#" class="button-highlighted">Search</a>
<a href="#" class="button-primary">Search</a>
```

![](img/faa0d738571cb7845db4182d73d9a51c_113_2.png)

此示例展示了如何将标准 <a href> 链接样式设置为类似按钮的外观，如图 4-15 所示。对于普通用户，他们永远不会知道这些是普通文本链接，因为它们看起来就像按钮一样。

![](img/faa0d738571cb7845db4182d73d9a51c_114_0.png)

图 4-15

## 链接

wrap 类内部的链接会自动采用标准 WordPress 管理员链接样式。但是，您可以通过多种方式修改默认样式。

```html
<div class="wrap">
    <?php screen_icon( 'plugins' ); ?>
    <h2>My Plugin</h2>
    <h2><a href="#">Testing Link</a></h2>
    <h3><a href="#">Testing Link</a></h3>
    <h4><a href="#">Testing Link</a></h4>
    <h5><a href="#">Testing Link</a></h5>
    <a href="#">Testing Link</a>
</div>
```

将任何链接包装在标题标签中可让您调整链接的大小，如图 4-16 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_114_1.png)

图 4-16

## 表单字段

WordPress 有一个专门用于表单的特殊表格类，称为 form-table。此类用于所有 WordPress 管理仪表板表单，包括每个设置页面。在插件中创建任何类型的选项时，这是一个有用的类。

```html
<div class="wrap">
    <?php screen_icon( 'plugins' ); ?>
    <h2>My Plugin</h2>
    <form method="POST" action="">
        <table class="form-table">
            <tr valign="top">
            <th scope="row"><label for="fname">First Name</label></th>
            <td><input maxlength="45" size="25" name="fname" /></td>
            </tr>
            <tr valign="top">
            <th scope="row"><label for="lname">Last Name</label></th>
            <td><input id="lname" maxlength="45" size="25" name="lname" /></td>
            </tr>
            <tr valign="top">
            <th scope="row"><label for="color">Favorite Color</label></th>
            <td>
                <select name="color">
                <option value="orange">Orange</option>
                <option value="black">Black</option>
                </select>
            </td>
            </tr>
            <tr valign="top">
             <th scope="row"><label for="featured">Featured?</label></th>
             <td><input type="checkbox" name="favorite" /></td>
            </tr>
            <tr valign="top">
             <th scope="row"><label for="gender">Gender</label></th>
             <td>
             <input type="radio" name="gender" value="male" /> Male
             <input type="radio" name="gender" value="female" /> Female
             </td>
            </tr>
            <tr valign="top">
             <th scope="row"><label for="bio">Bio</label></th>
             <td><textarea name="bio"></textarea></td>
            </tr>
            <tr valign="top">
             <td>
             <input type="submit" name="save" value="Save Options"
             class="button-primary" />
             <input type="submit" name="reset" value="Reset"
             class="button-secondary" />
             </td>
            </tr>
        </table>
    </form>
</div>
```

使用 form-table 可以让您的选项对插件用户来说看起来很熟悉。这能提供更好的用户体验，如图 4-17 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_115_0.png)

图 4-17

## 表格

HTML 表格是以易于阅读的布局显示行和列数据的绝佳方式。可以在 WordPress 中使用 widefat 类轻松对表格进行样式设置。

```html
<table class="widefat">
 <thead>
 <tr>
 <th>Name</th>
 <th>Favorite Holiday</th>
 </tr>
 </thead>
 <tfoot>
 <tr>
 <th>Name</th>
 <th>Favorite Holiday</th>
 </tr>
 </tfoot>
 <tbody>
 <tr>
 <td>Brad Williams</td>
 <td>Halloween</td>
 </tr>
 <tr>
 <td>Ozh Richard</td>
 <td>Talk Like a Pirate</td>
 </tr>
 <tr>
 <td>Justin Tadlock</td>
 <td>Christmas</td>
 </tr>
 </tbody>
</table>
```

widefat 类为 thead 和 tfoot HTML 标签设置了特定样式。这会对表格的标题和页脚进行样式设置，以匹配管理仪表板上的所有其他表格。该类还可以对所有表格数据进行样式设置，如图 4-18 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_116_0.png)

## 分页

如果您的插件包含记录列表，您可能需要分页，即将数据列表分成多个页面并提供链接来加载每个单独页面的方法。这有助于减少加载时间，并使浏览数据的用户体验更加简洁。您宁愿在一个页面上查看 500 条记录，还是查看 10 个页面，每个页面 50 条记录？

WordPress 有几个不同的类来对分页进行样式设置。以下是一个示例。

```html
<div class="tablenav">
<div class="tablenav-pages">
<span class="displaying-num">Displaying 1-20 of 69</span>
<span class="page-numbers current">1</span>
<a href="#" class="page-numbers">2</a>
<a href="#" class="page-numbers">3</a>
<a href="#" class="page-numbers">4</a>
<a href="#" class="next page-numbers">&raquo;</a>
</div>
</div>
```

首先，您需要将分页链接包装在 tablenav 和 tablenav-pages div 类中。displaying-num 类对您查看的记录进行样式设置。page-numbers 类以熟悉的 WordPress 格式对页面链接进行样式设置。将 current 或 next 添加到链接类可以为这些元素添加一些独特样式，如图 4-19 所示。

![](img/faa0d738571cb7845db4182d73d9a51c_116_1.png)

使插件设计与 WordPress 用户界面保持一致可以降低插件的学习曲线，因为用户会对所使用的设计和样式感到自在。这

