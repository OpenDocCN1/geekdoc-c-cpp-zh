
最爱颜色：

![](img/2b138c20966528ff3745bbe6412f8a7f_116_0.png)

图 4.10. Chrome 的颜色选择器控件，用于颜色输入类型

## 日期和时间

有新的日期和时间输入类型，其中一些包含在 HTML5 规范中，还有其他一些仍列在 HTML Living Standard 和 HTML5.1 草案中，可能面临被移除的风险。日期和时间输入类型已进入 HTML5 W3C 建议标准，而 datetime、datetime-local、month 和 week 则面临被移除的风险。所有日期和时间输入均接受按照 ISO 8601 标准格式化的数据。7

以下是可用的日期和时间输入类型：

- date: 包含日期（年、月、日），但不包含时间；例如，2004-06-24。
- time: 表示一天中的时间，使用军用格式（24 小时制）；例如，22:00 而不是 10:00 p.m.
- month: 仅包含年份和月份；例如，2012-12。
- week: 包含年份和周数（1 到 52）；例如，2011-W01 或 2012-W52。
- datetime: 包含日期和时间，中间用 "T" 分隔，后面跟随 "Z" 表示 UTC（协调世界时），或用 + 或 - 字符指定时区；例如，"2011-03-17T10:45:5:00" 表示 2011 年 3 月 17 日上午 10:45，时区为 UTC 减五小时（东部标准时间）。此值已从规范中移除，随后又重新加入。目前尚无支持。
- datetime-local: 与 datetime 相同，但省略了时区；主要区别在于 datetime-local 在支持日期和时间的浏览器中受支持，而 datetime 不受支持。

在这些类型中，最常用的是 date。规范要求浏览器显示日期控件。在撰写本文时，iOS 的 WebKit、Chrome 20+ 和 Opera 为这些值中的大多数提供日历控件。Internet Explorer 11、桌面版 Safari 和 Firefox 37 仍然不提供。

让我们将订阅开始日期字段更改为使用 date 输入类型：

```html
<label for="startdate">Please start my subscription on:</label>
<input type="date" min="1904-03-17" max="1904-05-17"
id="startdate" name="startdate" required aria-required="true"
placeholder="1904-03-17">
```

现在，当我们在 Opera、Chrome 或 iOS WebKit 中查看表单时，将看到日历控件，如图 4.11 所示。遗憾的是，目前无法使用 CSS 对其进行样式设置。

![](img/2b138c20966528ff3745bbe6412f8a7f_118_0.png)

图 4.11. 日历控件

对于 month 和 week 类型，浏览器显示的 UI 与 date 输入类型相似，但仅允许用户选择完整的月份或周。在这些情况下，无法选择单个日期；相反，点击某一天会选择整个月或整周。虽然这些浏览器支持 `datetime-local`，但不支持 `datetime`。`datetime` 已弃用。`month`、`week` 和 `datetime-local` 同样面临风险，但尚未遭遇同样的命运。Chrome 在版本 26 中失去了对 `datetime` 的支持，Opera 在版本 15 中失去支持，Safari 在 iOS7 中也失去支持。与其使用即将被弃用的 `datetime`，不如将 `date` 和 `time` 作为两个独立的输入类型来使用。

我们建议在使用 `date` 输入类型时包含最小值和最大值。与 `number` 和 `range` 类似，这是通过 `min` 和 `max` 属性来完成的。

我们之前添加到开始日期字段的 `placeholder` 属性，在支持日期选择器界面的浏览器中变得多余，但将其保留下来以指导 IE、Safari 和 Firefox 的用户，直到它们实现日期和时间控件，这很有意义。在所有浏览器都支持新输入类型的 UI 之前，占位符是向用户提示这些字段中预期数据类型的好方法。请记住，在不支持的浏览器中，它们看起来就像普通的文本字段。

## 动态日期

在我们的示例中，我们将 min 和 max 值硬编码到 HTML 中。如果希望最小值为当前日期的第二天——这对于报纸订阅开始日期很有意义——那么就需要每天更新 HTML。最好的处理方式是在服务器端动态生成允许的最小和最大日期。一点 PHP 代码就能派上大用场：

```php
<?php
function daysFromNow($days){
    $added = ($days * 24 * 3600) + time();
    return date("Y-m-d", $added);
}
?>
```

在我们之前使用静态日期的标记中，现在使用上述函数动态创建它们：

```html
<li>
    <label for="startdate">Please start my subscription on:
    </label>
    <input type="date" min="<?php echo(daysFromNow(1)); ?>"
    max="<?php echo(daysFromNow(91)); ?>" id="startdate"
    name="startdate" required aria-required="true"
    placeholder="<?php echo(daysFromNow(1)); ?>">
</li>
```

这样一来，用户只能输入在表单上下文中合理的日期。

您还可以将 step 属性与这些输入类型一起使用。例如，在 date 上设置 step="7" 将限制用户每周只能选择一天：具体是星期几取决于 min（如果存在），否则为当前星期几。在 time 输入上，step 属性必须以秒表示，因此在 time 输入类型上添加 step="900" 会导致输入以 15 分钟为增量递增。

## HTML5 中的其他新表单控件

我们已经介绍了 input 元素 type 属性的新值，以及大多数表单元素上有效的一些属性。但 HTML5 Web 表单仍有更多内容可供我们探索！HTML5 表单规范中有五个新表单元素：datalist、output、keygen、progress 和 meter。我们在上面介绍了 datalist。在上一章中，我们向您介绍了 progress 和 meter，因为它们在表单之外也常常很有用。那么，让我们回顾一下，看看另外两个元素。

### progress 和 meter 元素

最著名的两个 HTML5 元素是 progress 和 meter 元素。

meter 元素提供一个度量器，用于显示范围内的一般值。您提供最小值（min）和最大值（max），以及介于这两个值之间的所需值。虽然许多人认为它是一个具有类似某些数值输入类型属性的表单控件，但它没有 name 属性，在表单提交时不会被提交。

meter 将最小值默认为 0 或 meter 的值，以较低者为准。最大值默认为 1 或 meter 的值，以较高者为准。当存在最小值、最大值和最佳值，且值可以像考试成绩、油箱液位或血压一样上下波动时，请使用 meter。使用这三个属性，支持 meter 的浏览器（包括 Android 4.4+，但不包括 iOS7 或 IE11）将显示绿色度量器。

meter 使我们能够通过 low、high 和 optimum 值来显示值是否在正确范围内。如果值介于 min 和 low 之间，meter 显示黄色。如果值介于 low 和 high 之间，meter 显示绿色。如果值介于 high 和 max 之间，则显示红色。目前 optimum 值没有明显效果。

meter 元素不应用于指示进度；相反，应使用进度条来指示任务完成的百分比。

Progress 属性包括 max 和 value，进度始终在 0% 到 100% 完成之间。浏览器计算 value 占 max 的百分比，并相应调整进度条的长度。它显示一个部分填充的从灰色到蓝色的进度条，在 0% 时完全为灰色，在 100% 时完全为蓝色。

如果未包含 value，则进度条为不确定状态。Chrome、Opera、Safari 和 Firefox 将不确定的进度显示为动画条，而 IE 将其设置为动画点。

与 meter 不同，progress 仅朝着 max 值的 100% 方向发展。其呈现默认为 inline-block，因此您可以为 progress 元素设置宽度和高度。高度不会改变样式化条的实际高度（与 meter 不同），但会在其下方添加空间。

### output 元素

output 元素的目的是接受并显示计算结果。当用户可以看到值但不能直接操作它，且该值可以从表单中输入的其他值推导出来时，应使用 output 元素。一个示例用例可能是购物车中计算运费和税费后的总成本。

output 元素的值包含在开始标签和结束标签之间。通常，在浏览器中使用 JavaScript 来更新此值是有意义的。output 元素有一个 for 属性，用于引用其值参与 output 元素值计算的表单字段的 ID。

output 元素的 name 和 value 会随表单一起提交。

### keygen 元素

keygen 元素是一个用于生成公钥-私钥对并提交该密钥对中公钥的控件。Opera、Chrome、Safari、Android 和 Firefox 均支持此元素，将其呈现为一个下拉菜单，其中包含生成密钥长度的选项；不过，它们提供的选项各不相同。iOS7 和 IE11 仍然不支持。

keygen 元素引入了两个新属性：challenge 属性指定随公钥一起提交的字符串，keytype 属性指定生成的密钥类型。在撰写本文时，唯一受支持的 keytype 值是 rsa，这是一种常用于公钥加密的算法。

### contenteditable 属性

虽然为特定目的使用最合适的表单元素始终是最佳做法，但有时现有的表单元素无法满足我们的需求；例如，没有表单控件能充当一个良好的内联所见即所得文本编辑器。
