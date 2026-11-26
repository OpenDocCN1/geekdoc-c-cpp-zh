

**注意**

Although absolute positioning works for the hockey player sample page, it's not always a good idea for styling print-specific pages. More specifically, if you have a page that contains more than a printed page worth of content, you're better off using relative positioning and letting content flow onto multiple pages.

虽然绝对定位对冰球运动员示例页面有效，但为打印特定页面设置样式时，这并不总是个好主意。更具体地说，如果页面包含的内容超过一页打印页面的容量，你最好使用相对定位，让内容流向多个页面。

however, requires a bit of thought. Because you know that printed pages are a fixed size, you should use absolute positioning for all the elements on the printed page. This makes it much easier to place the content sections exactly where you want them. Finally, the last item on the list is very easy to accommodate by simply setting the display style property of the contact element to none.

不过，这需要一些思考。因为你知道打印页面的尺寸是固定的，所以应该对打印页面上的所有元素使用绝对定位。这样可以更轻松地将内容部分放置在你想要的位置。最后，列表中的最后一项非常容易处理，只需将联系元素的 display 样式属性设置为 none 即可。

Listing 25.1 shows the CSS code for the player_print.css style sheet, which incorporates these changes into a style sheet that is perfectly suited for printing hockey player pages.

清单 25.1 显示了 player_print.css 样式表的 CSS 代码，它将这些更改整合到一个非常适合打印冰球运动员页面的样式表中。

## LISTING 25.1 CSS Code for the Print-Specific Hockey Player Style Sheet

## 清单 25.1 针对打印特定冰球运动员页面的样式表 CSS 代码

```css
body {
    font-family: Verdana, Arial;
    font-size: 12pt;
    color: black;
}
div {
    padding: 9px;
}
div.title {
    font-size: 18pt;
    font-weight: bold;
    font-variant: small-caps;
    letter-spacing: 2px;
    position: absolute;
    left: 0in;
    top: 0in;
}
div.image {
    position: absolute;
    left: 0in;
    top: 0.5in;
}
div.info {
    position: absolute;
    left: 1.75in;
    top: 0.5in;
}
div.favorites {
    position: absolute;
    left: 1.75in;
    top: 2in;
}
```

## LISTING 25.1 Continued

## 清单 25.1 续

```css
div.footer {
    position: absolute;
    text-align: left;
    left: 0em;
    top: 9in;
}
table.stats {
    width: 100%;
    text-align: right;
    font-size: 11pt;
    page-break-inside: avoid;
    left: 0in;
    top: 3.75in;
}
div.contact {
    display: none;
}
.label {
    font-weight: bold;
    font-variant: small-caps;
}
tr.heading {
    font-variant: small-caps;
    background-color: black;
    color: white;
}
tr.light {
    background-color: white;
}
tr.dark {
    background-color: #EEEEEE;
}
th.season, td.season {
    text-align: left;
}
a, a:link, a:visited {
    color: black;
    font-weight: normal;
    text-decoration: none;
}
```

Probably the neatest thing about this code is how it uses inches (in) as the unit of measure for all the absolute positioning code. This makes sense when you consider that we think of printed pages in terms of inches, not pixels. If you study the code carefully, you'll notice that the text is all black, all special style formatting has been removed from the links, and content sections are now absolutely positioned (so that they appear exactly where you want them).

这段代码最巧妙的地方在于，它对所有绝对定位代码都使用英寸（in）作为度量单位。考虑到我们习惯用英寸而非像素来思考打印页面，这很合理。如果你仔细研究代码，会发现文本全是黑色，链接上的所有特殊样式格式都已移除，内容部分现在都采用了绝对定位（因此它们会出现在你想要的位置）。

## Viewing a Web Page in Print Preview

## 在打印预览中查看网页

Figure 25.4 shows the print-friendly version of a hockey player page as it appears in a browser’s Print Preview window.

图 25.4 显示了冰球运动员页面在浏览器“打印预览”窗口中的打印友好版本。

**FIGURE 25.4**
You can use Print Preview to view the print-friendly version of a web page before you print it.

**图 25.4**
你可以使用打印预览在打印网页之前查看其打印友好版本。

![](img/3870a92c21cd6c467f898ec70773caaf_516_0.png)

If Figure 25.4 had shown the entire page—all 11 inches of height and then some—you would have noticed that the print-friendly version of the page now includes the footer at the very bottom of the page (see Figure 25.5).

如果图 25.4 显示了整个页面——所有 11 英寸的高度以及更多——你会注意到，页面的打印友好版本现在在页面的最底部包含了页脚（参见图 25.5）。

![](img/3870a92c21cd6c467f898ec70773caaf_517_0.png)

**FIGURE 25.5**
The hockey player page was converted to a PDF document by printing it as an Adobe PDF.

**图 25.5**
冰球运动员页面通过作为 Adobe PDF 打印被转换为 PDF 文档。

Just to show you how print-friendly pages can be used in a practical situation, check out Figure 25.5. This figure shows the same hockey player page as a PDF document that can be viewed in Adobe Acrobat Reader.

为了向你展示打印友好页面在实际情况中的用法，请查看图 25.5。此图显示了同一冰球运动员页面作为 PDF 文档，可以在 Adobe Acrobat Reader 中查看。

> **NOTE**
> To learn more about Acrobat, visit http://www.adobe.com/products/acrobat/.

> **注意**
> 要了解有关 Acrobat 的更多信息，请访问 http://www.adobe.com/products/acrobat/。

Adobe's virtual printer can be used to “print” the hockey player web page to a PDF document. You might also find PDF converters such as DoPDF (http://www.dopdf.com/) will work for you for a lower cost than the Adobe Acrobat software. Printing to a PDF effectively creates a version of the print-friendly web page in a format that can be easily shared electronically for printing.

Adobe 的虚拟打印机可以用于将冰球运动员网页“打印”到 PDF 文档。你可能还会发现，像 DoPDF (http://www.dopdf.com/) 这样的 PDF 转换器对你来说比 Adobe Acrobat 软件成本更低。打印到 PDF 实际上会创建打印友好网页的一个版本，采用易于电子共享以供打印的格式。

## Summary

## 摘要

This chapter focused on a practical application of CSS that solves a common need: printing web pages. You began the chapter by learning what exactly constitutes a print-friendly web page. From there, you learned about the mechanism built into CSS that allows a page to distinguish between the media in which it is being rendered, and then you learned how to select a style sheet accordingly. And finally, you created a print-specific style sheet that was used to style a page just for printing. Although most users prefer viewing a page on a large computer screen to reading it on paper, there are times when a printed web page is a necessity. Be sure to give your web page visitors the utmost in flexibility by offering print-friendly pages.

本章重点介绍了 CSS 的一个实际应用，用于解决常见需求：打印网页。你在本章开始时了解了究竟什么是打印友好网页。随后，你了解了 CSS 中内置的机制，该机制允许页面区分其呈现的媒介，然后你学习了如何相应地选择样式表。最后，你创建了一个专门用于打印的样式表，用于仅为打印设置页面样式。虽然大多数用户更喜欢在大屏幕电脑上查看页面而不是在纸上阅读，但有时打印网页是必需的。请务必通过提供打印友好页面，为你的网页访问者提供最大程度的灵活性。

## Q&A

## 问答

Q. Can I use the `media` attribute of the `<link />` tag to create a style sheet specifically for viewing a web page on a handheld device?

Q. 我可以使用 `<link />` 标签的 `media` 属性来创建专门用于在手持设备上查看网页的样式表吗？

A. Yes. By setting the `media` attribute of the `<link />` tag to handheld, you specifically target handheld devices with a style sheet. You will likely see all mobile websites eventually shift toward this approach to serve mobile pages, as opposed to using specialized markup languages such as WML (Wireless Markup Language).

A. 可以。通过将 `<link />` 标签的 `media` 属性设置为 handheld，你可以使用样式表专门针对手持设备。你可能会看到所有移动网站最终都会转向这种方法来提供移动页面，而不是使用 WML（无线标记语言）等专用标记语言。

Q. Do I still need to provide printer icons on my pages so that they can be printed?

Q. 我是否仍需要在页面上提供打印机图标，以便它们可以打印？

A. No. The linked style sheet technique you learned about in this chapter allows you to support print-friendly web pages without any special links on the page. However, if you want to enable the user to view a print-friendly version of a page in a browser, you can link to another version of the page that uses the print-specific style sheet as its main (browser) style sheet. Or you can provide some “fine print” on the page that instructs the user to use the browser’s Print Preview feature to view the print-friendly version of the page.

A. 不需要。你在本章中学习的链接样式表技术允许你在页面上无需任何特殊链接即可支持打印友好网页。但是，如果你想让用户在浏览器中查看页面的打印友好版本，你可以链接到另一个版本的页面，该版本使用打印特定样式表作为其主（浏览器）样式表。或者，你可以在页面上提供一些“细则”，指导用户使用浏览器的打印预览功能来查看页面的打印友好版本。

## Workshop

## 研讨会

The workshop contains quiz questions and activities to help you solidify your understanding of the material covered. Try to answer all questions before looking at the “Answers” section that follows.

研讨会包含测验问题和活动，帮助你巩固对所学内容的理解。在查看后面的“答案”部分之前，请尝试回答所有问题。

## Quiz

## 测验

- 1. Does having a button to a print-friendly page mean the page is actually print-friendly?

- 1. 页面上有一个指向打印友好页面的按钮，是否意味着该页面实际上是打印友好的？

- 2. What happens to an external style sheet that is linked to a page without any `media` attribute specified?

- 2. 如果未指定任何 `media` 属性，链接到页面的外部样式表会发生什么情况？

- 3. How would you link a style sheet named `freestyle.css` to a page so that it applies only when the page is viewed on a television?

- 3. 你会如何将名为 `freestyle.css` 的样式表链接到页面，使其仅在页面在电视上查看时应用？

## Answers

## 答案

- 1. No—you still have to link to a page with a specific style sheet applied to the content so that it appears print-friendly.

- 1. 不——你仍然需要链接到一个对内容应用了特定样式表的页面，使其看起来是打印友好的。

- 2. The media attribute assumes its default value of all, which causes the style sheet to target all media types.

- 2. media 属性采用其默认值 all，这会导致样式表针对所有媒体类型。

- 3. Use the following in the `<head>` section of your HTML:

- 3. 在 HTML 的 `<head>` 部分中使用以下内容：

```
<link rel="stylesheet" type="text/css" href="freestyle.css" media="tv" />
```

## Exercises

## 练习

- Create a print-friendly style sheet for a page that has a fair number of colors and images. Be sure to add an extra `<link />` tag to the page that links in the print-specific style sheet.

- 为一个包含大量颜色和图片的页面创建打印友好样式表。请务必向页面添加一个额外的 `<link />` 标签，以链接打印特定样式表。

- If you're feeling really ambitious, try using the handheld value of the `<link />` tag's media attribute to create a handheld-specific version of one of your web pages. The concept is the same as creating a print-friendly page, except in this case you're dealing with an extremely constrained screen size instead of a printed page. You can test the page by publishing it and then opening it on a mobile phone or handheld browser.

- 如果你觉得非常有雄心，可以尝试使用 `<link />` 标签的 media 属性的 handheld 值，为你的某个网页创建一个手持设备专用版本。概念与创建打印友好页面相同，只不过在这里你面对的是极其受限的屏幕尺寸，而不是打印页面。你可以通过发布页面，然后在手机或手持浏览器中打开它来进行测试。

This page is intentionally left blank

本页故意留空

To this point, pretty much everything in this book has focused on getting information out to others. But you can also use your web pages to gather information from the people who read them.

到目前为止，本书中几乎所有内容都集中在将信息传递给他人。但你也可以使用网页从阅读它们的人那里收集信息。

Web forms enable you to receive feedback, orders, or other information from the users who visit your web pages. If you've ever used a search engine such as Google, Yahoo!, or Bing, you're familiar with HTML forms—those single field entry forms with one button that, when pressed, give you all the information you are looking for and then some. Product order forms are also an extremely popular use of forms; if you've ordered anything from Amazon.com or purchased something from an eBay seller, you've used forms. In this chapter, you learn how to create your own forms, but you learn only how to create the front-end of those forms. Working with the back-end of forms requires the knowledge of a programming language and is beyond the scope of this book. However, in some instances JavaScript can play a role in form processing, such as rudimentary form content delivery and validation.

Web 表单使你能够从访问你网页的用户那里接收反馈、订单或其他信息。如果你曾经使用过 Google、Yahoo! 或 Bing 等搜索引擎，那么你就熟悉 HTML 表单——那些带有一个按钮的单字段输入表单，按下按钮后，会给你提供你要查找的所有信息以及更多。产品订单表单也是表单的一种非常流行的用途；如果你曾经从 Amazon.com 订购过任何东西，或从 eBay 卖家那里购买过东西，那么你就使用过表单。在本章中，你将学习如何创建自己的表单，但你只学习如何创建这些表单的前端。使用表单的后端需要编程语言知识，超出了本书的范围。但是，在某些情况下，JavaScript 可以在表单处理中发挥作用，例如简单的表单内容传递和验证。

## How HTML Forms Work

## HTML 表单的工作原理

An HTML form is part of a web page that includes areas where users can enter information to be sent back to you, sent to another email address that you specify, sent to a database that you manage, or sent to another system altogether such as a third-party management system for your forms such as Salesforce.com.

HTML 表单是网页的一部分，包含用户可以输入信息的区域，这些信息将被发送回给你，发送到你指定的另一个电子邮件地址，发送到你管理的数据库，或者发送到完全不同的系统，例如你的表单的第三方管理系统，如 Salesforce.com。

Before you learn the HTML tags that are used to make your own forms, you should at least conceptually understand how the information from those forms makes its way back to you. The actual behind-the-scenes (the server-side

在学习用于创建表单的 HTML 标签之前，你至少应该从概念上理解这些表单中的信息是如何传回给你的。实际的幕后操作（服务器端

## WHAT YOU'LL LEARN IN THIS CHAPTER:

## 本章你将学习：

- How HTML forms work
- How to create the front-end of an HTML form
- How to name pieces of form data
- How to include hidden data in forms
- How to choose the correct form input controls for the situation
- How to submit form data
- Using the form object with JavaScript
- Sending form results by email
- Validating a form with JavaScript

- HTML 表单的工作原理
- 如何创建 HTML 表单的前端
- 如何命名表单数据片段
- 如何在表单中包含隐藏数据
- 如何为情况选择正确的表单输入控件
- 如何提交表单数据
- 将表单对象与 JavaScript 一起使用
- 通过电子邮件发送表单结果
- 使用 JavaScript 验证表单

