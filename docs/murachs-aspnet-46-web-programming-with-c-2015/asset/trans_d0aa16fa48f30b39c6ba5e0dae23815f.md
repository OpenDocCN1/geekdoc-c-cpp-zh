

## 某次回发后 Future Value 窗体的一些 HTML

```html
<body>
<img src="Images/MurachLogo.jpg" alt="Murach Logo"/>
<h1>401K Future Value Calculator</h1>
<form method="post" action="Default.aspx" onsubmit="javascript:return webForm_OnSubmit();" id="form1">
<div class="aspNetHidden">
<input type="hidden" name="__EVENTTARGET" id="__EVENTTARGET" value="" />
<input type="hidden" name="__EVENTARGUMENT" id="__EVENTARGUMENT" value="" />
<input type="hidden" name="__VIEWSTATE" id="__VIEWSTATE" value="wGkbSzuo7aJU79TqvVNILyVN0CXSkZCu8c1gQur3918hg..." />
</div>
<script type="text/javascript">
// One of several script elements that contain Javascript code
</script>
<div>
<table class="auto-style1">
<tr>
<td class="auto-style2">Monthly investment</td>
<td>
<select name="ddlMonthlyInvestment" id="ddlMonthlyInvestment" style="height:22px;width:14...">
<option selected="selected" value="50">50</option>
<option value="100">100</option>
<option value="150">150</option>
<option value="200">200</option>
<option value="250">250</option>
<option value="300">300</option>
<option value="350">350</option>
<option value="400">400</option>
<option value="450">450</option>
<option value="500">500</option>
</select>
</td>
</tr>
<tr>
<td class="auto-style2">Annual interest rate</td>
<td>
<input name="txtInterestRate" type="text" value="3.0" id="txtInterestRate" />
</td>
</tr>
<tr>
<td class="auto-style2">Number of years</td>
<td>
<input name="txtYears" type="text" value="10" id="txtYears" />
</td>
</tr>
<tr>
<td class="auto-style2">Future value</td>
<td>
<span id="lblFuturevalue" style="font-weight:bold;">$7,004.54</span>
</td>
</tr>
</table>
</div>
</body>
```

## 在浏览器中查看页面 HTML 的两种方式

- 从浏览器菜单中选择“查看→源代码”命令。
- 右键单击网页，从快捷菜单中选择“查看源代码”命令。

## 描述

- 当浏览器请求 ASP.NET 页面时，ASP.NET 会为该页面生成 HTML，并将该 HTML 返回给浏览器。
- 视图状态数据存储在 HTML 中的隐藏输入字段内。这些数据经过编码，因此无法读取。
- 如果页面包含验证控件，则页面的 HTML 包含用于执行验证的 JavaScript 脚本元素。
- 用户在页面中输入的值会作为 HTML 的一部分返回给浏览器。

## 视角

本章的目的是教你使用 Visual Studio 创建单页 ASP.NET 应用程序的基本技能。如果你已经使用 Visual Studio 和 C# 开发过 Windows 应用程序，那么掌握这些技能应该不会有任何困难。你只需要习惯使用 Web 服务器控件和验证控件的属性与事件。

不过，正如你在下一章中将看到的，你还应具备扎实的 HTML 和 CSS 技能。这样，你就可以将网页的内容（HTML）与其格式（CSS）分离开来，从而更轻松地开发和维护 Web 应用程序的页面。你还将在下一章中学习使用 Bootstrap 的基础知识，这有助于开发可在不同尺寸设备上显示的页面。

## 术语

- 模板
- 目标框架
- 默认模板
- Web 窗体
- Web 窗体设计器
- 设计器
- 工具箱
- 解决方案资源管理器
- 属性窗口
- 源代码视图
- 设计视图
- 拆分视图
- IIS Express
- 流式布局
- IntelliSense
- 代码片段
- Web 服务器控件
- 智能标记菜单
- 属性
- 验证控件
- 验证器
- 必填字段验证器
- 范围验证器
- 非侵入式验证
- jQuery
- 事件处理程序
- 代码编辑器
- 语法错误
- 异常

## 总结

- 你从 *模板* 创建 Web 应用程序，该模板决定了 Visual Studio 向项目添加的文件夹和文件。
- *目标框架* 决定了应用程序可用的功能。默认情况下，Web 应用程序的目标框架为 .NET Framework 4.5.2。
- 使用 Visual Studio 设计 *Web 窗体* 时，主窗口是 *Web 窗体设计器*（或简称 *设计器*）。它由 *工具箱*、*解决方案资源管理器* 和 *属性窗口* 支持。
- 使用设计器构建 Web 窗体时，可以使用 *源代码视图*、*设计视图* 或 *拆分视图*。
- 在源代码视图中，IntelliSense 和代码片段可帮助你输入 HTML 元素和 Web 服务器控件的标记和属性。在设计视图中，工具箱可让你轻松地将 Web 服务器控件添加到窗体，属性窗口可帮助你设置控件的属性。
- ASP.NET 提供验证控件，用于客户端和服务器端数据验证。对于客户端验证，用户的浏览器必须启用 JavaScript，但大多数浏览器默认已启用。
- 当 Web 应用程序使用非侵入式验证时，ASP.NET 会使用名为 jQuery 的 JavaScript 库进行验证。当你新建 Web 应用程序时，该选项默认处于开启状态。
- Visual Studio 提供带有 IntelliSense 和代码片段的代码编辑器，可让你更轻松地输入 Web 应用程序所需的事件处理程序和其他方法的 C# 语句。
- 可触发事件处理程序的页面事件包括 Init、Load 和 PreRender 事件。前两个事件在每次从服务器请求页面时引发。最后一个事件在为页面生成 HTML 之前立即引发。
- 可触发事件处理程序的服务器控件事件包括按钮的 Click 事件、文本框的 TextChanged 事件、复选框或单选按钮的 CheckedChanged 事件，以及列表的 SelectedIndexChanged 事件。
- 页面的 IsPostBack 属性可用于判断页面是从浏览器回发还是首次加载。页面的 IsValid 属性可用于判断验证控件是否已确认所有输入均有效。
- 如果尝试运行 C# 代码中存在语法错误的 Web 窗体，Visual Studio 将停止编译程序集，并在错误列表窗口中显示错误。
- 当 ASP.NET 无法执行 C# 代码中的某条语句时（即使该代码可无错误编译），就会发生异常。此时，你需要停止应用程序，查找异常原因并修复它。
- 如果在浏览器中显示页面时查看源代码，可以看到用于视图状态的隐藏字段、用于数据验证的脚本，以及为服务器控件生成的 HTML。

## 在做本书练习之前...

如果你尚未安装，则需要安装本书所需的软件以及可下载的应用程序。附录 A 演示了如何执行此操作。

## 练习 2-1 构建 Future Value 应用程序

本练习将指导你完成本章中介绍的 Future Value 应用程序的开发过程。这将让你有机会尝试 Visual Studio 提供的众多功能。

### 启动、关闭和重新打开 Web 应用程序

- 1. 如图 2-1 和 2-2 所示，使用空模板启动 Web 应用程序。将应用程序命名为 Ex02FutureValue，并将其存储在 C:\aspnet46_cs 目录中。
- 2. 如图 2-3 所示，添加 Web 窗体并将其命名为 Default.aspx。
- 3. 向项目中添加名为 Images 的文件夹，并使用图 2-5 中的技术将 MurachLogo.jpg 文件添加到该文件夹。该 jpg 文件位于 C:\aspnet46_cs 目录中。
- 4. 如图 2-6 所示关闭应用程序，如果系统提示保存更改，请保存。然后，如图所示重新打开应用程序。

### 使用 Web 窗体设计器构建窗体

- 5. 打开 Default.aspx Web 窗体并切换到源代码视图。在 HTML 的 head 部分的 title 元素中键入“Chapter 2: Future Value”。
- 6. 将光标移动到 body 开始标记的末尾，按 Enter 键创建新行。接下来，从解决方案资源管理器的 Images 文件夹将 Murach 徽标文件拖动到新行。这应会创建一个带有正确编码的 src 属性的 img 元素。现在，为该元素添加 alt 属性，其值为“Murach Logo”，然后切换到设计视图以查看更改。
- 7. 切换到源代码视图，将插入点放在 img 元素之后，并添加一个 h1 元素，其内容为“401K Future Value Calculator”。
- 8. 切换到设计视图以查看此更改。然后，按 F5 在默认浏览器中运行窗体。这会自动保存对 Default.aspx 文件的更改。窗体在默认浏览器中显示后，关闭浏览器。如果默认浏览器是 Internet Explorer，这将停止应用程序。
- 9. 返回 Visual Studio。如果工具箱不可用，则表示 Web 窗体仍在运行。因此，单击 Debug 工具栏中的 Stop Debugging 按钮以停止应用程序。
- 10. 在源代码视图中，将插入点放在 div 标记内。然后，在设计视图中，使用图 2-8 中的技术添加一个包含六行两列的表格。接下来，将表格前四行中显示的文本添加到表格第一列中。然后，如图所示，拖动第一列的右边缘以减小其宽度。

