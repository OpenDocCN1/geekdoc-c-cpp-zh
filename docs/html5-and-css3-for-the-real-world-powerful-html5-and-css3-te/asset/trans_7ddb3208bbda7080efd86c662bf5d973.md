
font-weight: bold;
font-style: normal;
}

你并不是在告诉浏览器将字体设置为粗体；而是在告诉它，这 *就是* 该字体的粗体变体。这可能会让人困惑，但在 `@font-face` 规则声明中使用 `font-weight` 或 `font-style` 描述符是有原因的。你可以为同一字体系列名称声明多个字体来源：

```
@font-face {
  font-family: 'CoolFont';
  font-style: normal;
  src: url(fonts/CoolFontStd.woff);
}

@font-face {
  font-family: 'CoolFont';
  font-style: italic;
  src: url(fonts/CoolFontItalic.woff);
}

.whichFont {
  font-family: 'CoolFont';
}
```

请注意，这两个 at 规则使用相同的 font-family 名称但不同的字体样式。在此示例中，`.whichFont` 元素将使用 `CoolFontStd.woff` 字体，因为它与该 at 规则中给出的样式匹配；但是，如果该元素继承了斜体字体样式，它将改为使用 `CoolFontItalic.woff` 字体。

## Unicode 范围描述符

另可使用的是 `unicode-range` 描述符，用于定义字体支持的 Unicode 字符范围。如果省略此属性，则字体文件中包含的整个字符范围都将被提供。

它的示例如下：

```
unicode-range: U+000-49F, U+2000-27FF, U+2900-2BFF, U+1D400-1D7FF;
```

如果你要包含 Unicode 范围，创建仅包含该范围内字符的字体文件是合理的，以减少带宽和内存消耗。可将桌面字体转换为 EOT、WOFF、WOFF2、TTF、OTF 和 SVG 的工具（例如 Font Squirrel Generator，⁵）能够创建仅包含所需字符的非常小的字体资源；不过，你需要注意包含所有可能需要的字符。此外，如果你希望在保持所需外观和感觉的同时启用内容翻译，则可能需要包含任何翻译所需的字符。创建这些较小文件的过程将在稍后介绍。不幸的是，此功能目前尚未得到良好支持。⁶。

## 应用字体

使用 @font-face 语法声明字体后，你就可以在 CSS 中像引用任何普通系统字体一样引用它：将其作为 font-family 属性的值包含在字体栈中。最好还声明一个或两个备用字体，以防嵌入式字体加载失败。

让我们来看一下《HTML5 先驱》中的一个示例：

```
h1 {
    text-shadow: #ffffff 1px 1px;
    font-family: LeagueGothic, Tahoma, Geneva, sans-serif;
    text-transform: uppercase;
    line-height: 1;
}
```

我们的两个嵌入式字体在样式表的多个位置都有使用，但你已经明白意思了。

## 法律注意事项

我们在网站上包含了两种字体的标记，但尚未放置字体文件本身。我们在网上免费找到了这两种字体。它们都获得了免费软件许可；也就是说，它们可用于个人和商业用途。通常，这是你应该用于 @font-face 的唯一字体类型，除非你使用第三方服务。

使用 @font-face 与在图像文件中使用某种字体有何不同？由于在互联网上拥有网站，你的字体源文件将托管在公开可用的 Web 服务器上。理论上，任何人都可以下载它们。事实上，为了呈现页面上的文本，浏览器必须下载字体文件。通过使用 @font-face，你正在将字体分发给访问你网站的每个人。因此，要在网站上包含字体，你需要合法获得分发该字体的许可。

拥有或购买字体并不赋予你重新分发它的合法权利——这就像在 iTunes 上购买一首歌曲并不赋予你将其放在网站上供任何人下载的权利一样。允许你分发字体的许可证比允许你在一台计算机上用于个人甚至商业用途的许可证更昂贵（也更少见）。

有几个网站提供带有 Creative Commons、7 共享软件或免费软件许可的免费可下载 Web 字体。或者，还有付费和订阅服务允许你购买或租赁字体，通常会提供现成的脚本或样式表，使其易于与 @font-face 一起使用。

提供 Web 字体服务的网站包括 Typekit,8 Typotheque,9 Webtype,10 Fontdeck,11 和 Fonts.com.12。

Google 的 Web 字体目录13 拥有不断增长的免费字体集合，并托管在 Google 的服务器上。它只需为你提供一个指向包含所有必需 @font-face 规则的样式表的 URL，因此你只需在文档中添加一个 link 元素，并在 CSS 的 font-family 声明中添加字体名称，即可开始使用字体。

在选择服务时，字体选择和价格当然很重要，但还有其他注意事项。请确保你选择使用的任何服务都会考虑下载速度。如前所述，字体文件可能相当大，可能包含几千个字符。优质服务允许你选择字符子集以及字体样式子集，以减小文件大小。还要记住，有些服务需要 JavaScript 才能运行。

## 创建各种字体文件类型：Font Squirrel

如果你拥有合法分发的字体，则无需使用上述任何字体服务。不过，你需要将字体转换为各种所需格式，以提供性能最佳的文件格式，同时支持市场上的每种浏览器。那么，如何将字体转换为所有这些格式呢？

为此目的，最简单的工具之一是 Font Squirrel 的 @font-face 生成器。14 该服务允许你只需点击几下鼠标即可从桌面选择字体，并将其转换为 TTF、EOT、WOFF、WOFF2、SVG、SVGZ，甚至 Base64 编码版本。15

默认情况下，生成 @font-face 工具包时选择的是“最佳”选项；但是，在某些情况下，你可以通过选择“专家...”并创建字符子集来减小文件大小。与其在字体文件中包含每个可以想象的字符，不如将其限制为你知道将在网站上使用的字符。

例如，在《HTML5 先驱》网站上，Acknowledgement Medium 字体仅用于特定的广告块和标题，因此我们只需要一小组字符。使用此字体设置的所有文本均为大写，因此让我们将字体限制为大写字母、标点符号和数字，如图 9.3 所示。

![](img/2b138c20966528ff3745bbe6412f8a7f_250_0.png)

图 9.3. 在 Font Squirrel 的 @font-face 生成器中选择字符子集

图 9.9 显示了我们的子集字体文件大小与默认字符集相比如何。在我们的例子中，仅大写和标点的字体比默认字符集小 25% 到 30%。Font Squirrel 甚至允许你为子集指定某些字符，因此如果你知道不会使用它们，就无需包含字母表中的所有字母。只需记住，如果你的文本可能被翻译，则可能需要包含原始内容中没有的字符。

| 文件 | 大小 |
|---|---|
| acknowledgement-subset.eot | 12 KB |
| acknowledgement-subset.svg | 25 KB |
| acknowledgement-subset.ttf | 20 KB |
| acknowledgement-subset.woff | 12 KB |
| Acknowledgement-webfont.eot | 29 KB |
| Acknowledgement-webfont.svg | 37 KB |
| Acknowledgement-webfont.ttf | 29 KB |
| Acknowledgement-webfont.woff | 16 KB |

图 9.4. 子集字体的文件大小可以小得多

对于 League Gothic 字体，我们需要一个更扩展的字符子集。此字体用于文章标题，与我们的广告一样均为大写，因此我们可以再次省略小写字母；但是，我们应该考虑标题内容可能包含更广泛的可能字符。此外，用户可能会使用浏览器内工具或 Google Translate 来翻译页面上的内容——在这种情况下，可能需要其他字符。因此，对于 League Gothic，我们将使用默认的基本子集——这将提供西方语言所需的所有字符。
