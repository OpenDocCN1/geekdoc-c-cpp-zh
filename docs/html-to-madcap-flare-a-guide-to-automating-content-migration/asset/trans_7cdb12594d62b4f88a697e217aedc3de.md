

```php
$d->formatOutput = true;
$d->load($value);
$px = new DOMXPath($d);
$ns = $d->documentElement->namespaceURI;
if($ns) {
	$px->registerNamespace("ns", $ns);
	$nodes = $px->query("//ns:body");
} else {
	$nodes = $px->query("//body");
}
foreach ($nodes as $node){
	foreach ($node->childNodes as $n) {
		if ( !preg_match('/^h[1-6]$/', $n->nodeName) ) {
			$import = $new_doc->importNode($node, true);
			$body_node->appendChild($import);
		}
	}
}
} else { //plain text, create a <p>
	$pnode = $new_doc->createElement('p', $value);
	$body_node->appendChild($pnode);
}
}
?>
```

### C.3. 创建 <glossaryTerm> 标签

与版本 12 的脚本类似，此脚本将任何指向 HTML 术语表页面的引用替换为 <glossaryTerm> 标签。因为版本 11 没有 glossTerm 属性，生成的 <glossaryTerm> 标签更简单。以下是术语引用的示例：

```
<MadCap:glossaryTerm>Term</MadCap:glossaryTerm>
```

示例 C.3 中的脚本替换了示例 7.8 中的脚本。因为没有 glossTerm 值需要查找，所以不需要传入 Flare 术语表文件的名称。

与版本 12 的脚本一样，不能保证所有术语表引用都会被转换。要确定脚本是否成功，请按照第 9 章中第 9.6.1 节“使用项目分析”的说明操作。

如果您升级到版本 12，可以选择自动升级任何术语表引用。

### 示例 C.3 – 创建 <MadCap:glossaryTerm> 标签的脚本（版本 11）

```php
<?php
/**
* Replace any glossary hrefs with glossaryTerms. This script
* converts any internal glossary hrefs:
* <a href="glossary.html#term">Term</a>
* to:
* <MadCap:glossaryTerm>Term</MadCap:glossaryTerm>
* @param string $argv[1] The HTML glossary file
*/
$glossary = $argv[1];
//find all HTML files in the current directory
foreach (glob("./*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $changed = false;
    $d = new DOMDocument();
    $d->formatOutput = true;
    $d->load($file);
    $xpath = new DOMXPath($d);
    //get namespace
    $ns = $d->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
        //find all
        $elements = $xpath->query("//ns:a[@href]");
    } else {
        $elements = $xpath->query("//a[@href]");
    }
    if($elements->length > 0) {
        foreach ($elements as $node) {
            $href = $node->getAttribute("href");
            if (strpos($href, $glossary) !== false) {
                $xref = $d->createElement('MadCap:glossaryTerm', $node->nodeValue);
                $parent = $node->parentNode;
                $parent->replaceChild($xref, $node);
                $changed = true;
            }
        }
        if ($changed) {
            $d->save($file);
        }
    }
}
?>
```

[19] 为 Flare 11 创建的术语表可以与 Flare 12 一起使用。如果您升级到版本 12，可以选择升级您的术语表。

## 附录 D. 打印用术语表输出文件示例

本附录包含一个可与 Flare 打印输出一起使用的 HTML 术语表页面。要在 Flare 12 中创建 HTML 术语表页面，请使用示例 7.7 中的脚本；要在 Flare 11 中创建一个，请使用示例 C.2 中的脚本。

```xml
<?xml version="1.0" encoding="utf-8"?>
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml"
 xmlns:MadCap="http://www.madcapsoftware.com/Schemas/MadCap.xsd"
 MadCap:conditions="Default.PrintOnly">
<head>
<title>Glossary</title>
<style type="text/css">
p.gloss_letter
{
 padding: .25em;
 margin-top: .5em;
 margin-bottom: .75em;
 font-size: 16pt;
 background-color: #ddd;
 page-break-after: avoid;
}
p.gloss_term
{
 font-weight: bold;
 page-break-after: avoid;
}
h1.no_number
{
 mc-auto-number-format: ''; /*no hl numeration*/
}
</style>
</head>
<body>
<h1 class="no_number">Glossary</h1>
<p class="gloss_letter">
A
</p>
<p class="gloss_term">
Apache FOP
</p>
<p>Apache FOP is an open-source Java application that converts XSL
Formatting Object files to PDF format. There are DocBook transform
files for creating <a class="link" href="db.gloss.html#db.gloss.fo" title="(XSL) Formatting Objects">FO</a> output. The latest stable
version of this program is version 1.1.</p>
<p class="gloss_letter">
X
</p>
<p class="gloss_term">
XHTML
</p>
<p>XHTML is a more well-formed version of HTML; unlike HTML it requires strict XML syntax. EPUB files must use XHTML rather than HTML. In this book the terms "HTML" and "XHTML" are usually used interchangeably.</p>
<p class="gloss_term">
XInclude
</p>
<p>Use XInclude statements to include documents in a "main" document. Use of XIncludes within DocBook is described in <a class="xref" href="db.xinclude.html" title="Including Files">the section called "Including Files"</a>. XInclude is defined by the World Wide Web Consortium (W3C) standard at <a class="link" href="http://www.w3.org/TR/xinclude/" target="_top">XML Inclusions (XInclude) Version 1.0</a>.</p>
</body>
</html>
```

此示例包含带有 CSS 指令的 <style> 元素。您也可以将 <style> 元素的内容放在 Content\Resources\Stylesheets 目录中的 CSS 文件中，并将 CSS 文件与目标文件或项目文件关联。然后，您可以使用 Flare 样式编辑器操作这些样式。因为这些样式仅适用于打印输出，请将它们放在 CSS 文件的 @media print 部分中。

## 附录 E. 导入 DocBook

DocBook 是由 [OASIS](https://www.oasis-open.org/) 维护的 XML 标准。与 DITA 类似，DocBook 是为技术传播者设计的。它在计算机行业和开源软件社区中被广泛使用。DocBook 是为 Flare 创建内容的绝佳选择，如果您需要将内容从 DocBook 迁移到 Flare，应该可以轻松完成。

您无法直接将 DocBook 内容导入 Flare。但是，DocBook 有一组开源样式表，可生成可轻松导入 Flare 的 HTML。以下是 DocBook 与 Flare 配合良好的几个原因：

- 您可以严格控制分块。
- 您可以轻松创建有效的 XHTML。
- 您可以完全控制 ToC 文件。如果您希望在 Flare 中保留与 DocBook 中相同的结构，可以使用 DocBook 样式表生成顶级 ToC，并可靠地将该 ToC 转换为 Flare TOC。
- 您可以包含或排除对 CSS 和 JavaScript 文件的引用。
- 表格和其他结构包含在 `class` 属性已设置的 `<div>` 标签中，因此您可以单独为它们设置样式。
- 您可以轻松删除编号和标签。
- 您可以轻松从 DocBook 生成的 HTML 中创建 List-Of 代理。

本附录介绍如何设置 DocBook 样式表以生成可轻松导入 Flare 的 HTML。我假设您已安装 DocBook 样式表，并熟悉如何设置参数和创建简单的自定义。如果您不熟悉 DocBook 样式表，即使您很了解它们，我也推荐 _DocBook XSL：完整指南_[Stayton, 2007]（Bob Stayton 著），该书有印刷版和在线版，网址为 http://sagehill.net。它提供了关于下载、安装、运行和自定义 DocBook 样式表的详细说明。

### E.1. 输出格式

本附录中的建议基于 DocBook 5.0 和用于 XHTML 输出的 DocBook 1.78.1 版 XSL 样式表。您可以使用 Flare UI 导入使用 DocBook 样式表创建的 XHTML 文件，也可以使用操作系统将输出文件直接复制到 Flare `Content` 目录。

### E.2. 分块参数

以下分块参数对将文件导入 Flare 有直接影响。

- **chunkoutput.encoding**: 确定输出编码。默认值为 `UTF-8`。

- **chunk.section.depth**: 确定输出中文件分块的级别。默认情况下，此参数设置为 1，这告诉 DocBook 分块器为每个章节[20]和每个一级部分创建单独的 HTML 文件，但有一个例外。默认情况下，分块器将第一个一级部分包含在其章节的 HTML 文件中。chunk.first.sections 参数控制此操作。如果将 chunk.section.depth 的值设置为 2，分块器将在二级部分进行分块，依此类推。此参数的最佳值取决于您的原始内容以及您的 DocBook 内容适合作为有意义的独立主题的程度。

- **chunk.first.sections**: 确定章节中的第一个部分是应显示为单独的 HTML 文件还是出现在章节文件中。默认情况下，此参数设置为 0，这告诉分块器将章节的第一个部分包含在章节文件中，以及第一个 <section> 标签之前的任何内容。

- **chunk.tocs.and.lots**: 确定是否为主 ToC 创建单独的文件。默认情况下，此参数设置为 0，这告诉样式表将 ToC 放在 index.html 文件中且不创建单独的文件。如果设置为 1，样式表将创建文件名以 -toc.html 结尾的 ToC。无论此参数的设置如何，ToC 列表元素始终可识别，因为样式表将 class 属性的值设置为 toc。

创建仅包含 ToC 的单独文件可能很有用。如果您使用脚本来处理 ToC，则包含 ToC 的文件名是一致的。如果顶级标记是 <book>，则为 bk01-toc.html；如果顶级标记是 <article>，则为 ar01-toc.html。另一个优点是，您知道此文件仅包含 ToC，不包含其他内容。

- **chunk.separate.lots**: 确定是否为表格、公式、图形和示例创建单独的 ToC 文件。默认情况下，此参数设置为 0，不创建单独的 ToC 文件。保持此参数不变，因为 Flare 使用 List-Of 代理来执行此功能。

- **html.ext**: 定义单个分块文件的文件扩展名。此参数的默认值为 .html（请注意，点 "." 必须是值的一部分）。Flare 创建的文件使用 .htm 扩展名。但是，您可能希望使用不同的扩展名以区分导入的文件和本机文件。

- **suppress.header.navigation** 和 **suppress.footer.navigation**: 确定是否在每个 HTML 页面的页眉或页脚中创建导航链接。默认情况下，这些参数设置为 0，即打开导航链接。因为 Flare 单独处理导航，所以应将此参数设置为 1。

### E.3. ToC 参数

DocBook 5.0 没有与 Flare TOC 文件直接对应的内容。[21] DocBook 文档是分层的，该分层结构决定了 ToC 的顺序。由于

