

没有二级或三级条目的条目 – 使用示例 E.3 中的脚本转换为 Flare 关键字。

为此，将 DocBook 参数 **index.links.to.section** 设置为 0，这会告诉样式表创建目标锚点标签，其 **class** 属性设置为 **indexterm**。这些目标锚点出现在应放置 `<MadCap:keyword>` 标签的位置。

在包含索引文件的目录中运行示例 E.3 中的脚本，并将该文件名作为参数传递。该脚本将所有 indexterm 锚点捕获到数组中，查找它们，并用 `<MadCap:keyword>` 标签替换它们。

## 示例 E.3 – 转换 DocBook 索引的脚本

```
<?php
/**
 * Convert DocBook generated index file,
 * works for <primary> only.
 * index.links.to.section must be off
 * @param string $Argv[1] The index file
 *@*/
$source = $Argv[1]; ①
$doc = new DOMDocument();
$doc->load($source);
$arr = createArray($doc);
createIndexEntry($arr);
/**
 * Create key=>value array of link and index term
 * @param DOMDocument $doc The index file
 * @return Array
 */
function createArray($doc) { ②
	$a = Array();
	$xpath = new DOMXPath($doc);
	$Ns = $doc->documentElement->namespaceURI;
	if($Ns) {
		$xpath->registerNamespace("ns", $Ns);
		$Elements = $xpath->query("//ns:dt/ns:a");
	} else {
		$Elements = $xpath->query("//dt/a");
	}
	$node = $Elements->item(0);
	if(! $node) {
		exit("Anchors not found.");
	}
	foreach ($Elements as $e){
		$val = trim($e->parentNode->firstChild->nodeValue, ", ");
		$a[$e->getAttribute("href")] = $val;
	}
	return $a;
}
/**
 * Create a MadCap:keyword for each item in an index file.
 * @param Array $arr key/value array of anchor and term
 */
function createIndexEntry($arr) {
foreach ($arr as $i => $value) { ③
    //get file name from $i
    $file = parse_url($i, PHP_URL_PATH); ④
    //find anchor
    $anchor = parse_url($i, PHP_URL_FRAGMENT);
    $doc = new DOMDocument();
    $doc->load($file);
    $xpath = new DOMXPath($doc);
    $ns = $doc->documentElement->namespaceURI;
    if($ns) {
        $xpath->registerNamespace("ns", $ns);
        $elements = $xpath->query("//ns:a[@id='$anchor']");
    } else {
        $elements = $xpath->query("//a[@id='$anchor']");
    }
    //there should only be one anchor
    $node = $elements->item(0);
    if(! $node) {
        echo "Anchor not found!";
        continue;
    }
    //replaceChild
    $key = $doc->createElement('MadCap:keyword');
    $key->setAttribute('term', $value);
    $parent = $node->parentNode;
    $parent->replaceChild($key, $node); ⑤
    //save file
    $doc->save($file);
}
?>
```

- 1 从包含 HTML 文件的目录运行，传入索引文件名。
- 2 此函数创建锚点和术语的关联数组。
- 3 遍历锚点/术语数组。
- 4 将页面名与锚点分开，以便加载正确的文档。
- 5 用 <MadCap:keyword> 标签替换锚点。

运行此脚本后，在导入前删除由 DocBook 样式表生成的索引文件；Flare 不需要此文件。

## E.10. 摘要

您如何使用 DocBook 以及如何使用 Flare 将决定如何设置各种参数，以及 DocBook 项目转换为 Flare 项目的难易程度。虽然 Flare 面向创建独立主题，但它常用于创建本可由 DocBook 创建的文档。转换为分块 HTML 的 DocBook `<book>` 可以轻松具有与作为三窗格目标输出的 Flare 项目相同的结构。

DocBook 的某些方面无法转换为 Flare。例如，您通常在转换过程中解析 DocBook 分析指令，因此它们不会传递到 HTML 输出，因而 Flare 无法使用。但是，DocBook 样式表的灵活性使得可以微调输出，以使导入 Flare 变得无缝。如果您按照第 12 章所述设置原型项目，则可能能够创建完全自动化的流程，从 DocBook 源转换、导入并构建 Flare 输出。

## 示例 E.4 – DocBook 的示例 XSL 自定义文件

```
<xsl:stylesheet xmlns:xsl="http://www.w3.org/1999/XSL/Transform"
 xmlns:d="http://docbook.org/ns/docbook" version="1.0">

<!--- Parameters optimized for Flare. Where there is no
 optimal value, the default is shown. --->

<!--- Chunking parameters --->
<xsl:param name="chunker.output.encoding">UTF-8</xsl:param>
<xsl:param name="chunk.section.depth">1</xsl:param>
<xsl:param name="chunk.first.sections">0</xsl:param>
<xsl:param name="chunk.tocs.and.lots">1</xsl:param>
<xsl:param name="chunk.separate.lots">0</xsl:param>
<xsl:param name="html.ext">.html</xsl:param>
<xsl:param name="suppress.header.navigation">1</xsl:param>
<xsl:param name="suppress.footer.navigation">1</xsl:param>

<!--- TOC parameters --->
<xsl:param name="generate.toc">
 article toc,title
 book toc,title
</xsl:param>
<xsl:param name="toc.section.depth">2</xsl:param>
<xsl:param name="toc.list.type">dl</xsl:param>

<!--- CSS parameters --->
<xsl:param name="html.stylesheet"></xsl:param>
<xsl:param name="docbook.css.source"></xsl:param>
<xsl:param name="custom.css.source"></xsl:param>
<xsl:param name="generate.css.header">0</xsl:param>
<xsl:param name="css.decoration"/></xsl:param>

<!-- JavaScript parameter -->
<xsl:param name="html.script"/></xsl:param>

<!-- Table parameters -->
<xsl:param name="table.borders.with.css"/></xsl:param>

<!-- Admonition parameters -->
<xsl:param name="admon.graphics"/></xsl:param>
<xsl:param name="admon.textlabel"/></xsl:param>

<!-- Glossary and index parameters -->
<xsl:param name="glossterm.auto.link"/></xsl:param>
<xsl:param name="glossentry.show.acronym"/></xsl:param>
<xsl:param name="index.links.to.section"/></xsl:param>

<!-- Label and numbering parameters -->
<xsl:param name="chapter.autolabel"/></xsl:param>
<xsl:param name="appendix.autolabel"/></xsl:param>
<xsl:param name="section.autolabel"/></xsl:param>
<xsl:param name="part.autolabel"/></xsl:param>

<xsl:param name="local.l10n.xml" select="document(' ')"/>
<l:i10n xmlns:l="http://docbook.sourceforge.net/xmlns/l10n/1.0">
  <l:l10n language="en">
    <l:context name="title">
      <l:template name="table" text="%t Table"/>
      <l:template name="figure" text="Figure - %t"/>
      <l:template name="example" text="Example - %t"/>
    </l:context>
    <l:context name="xref-number-and-title">
      <l:template name="table" text="the &#8220;%t&#8221; table"/>
      <l:template name="figure" text="the &#8220;%t&#8221; figure"/>
      <l:template name="example" text="the &#8220;%t&#8221; example"/>
      <l:template name="section" text="&#8220;%t&#8221;"/>
      <l:template name="appendix" text="&#8220;%t&#8221;"/>
      <l:template name="chapter" text="&#8220;%t&#8221;"/>
    </l:context>
  </l:l10n>
</l:i10n>

<xsl:template match="d:table|d:figure|d:example|d:glossary"
       mode="label.markup"/>
</xsl:stylesheet>
```

[20] 此处我使用 chapter 术语，但分块参数也适用于文章、附录等。

[21] DocBook 5.1 引入了 <assembly> 标签，它确实类似于 Flare TOC。但是，本附录假设您使用的是 DocBook 5.0。

## 术语表

### 锚点

HTML 锚点标签 <a> 执行两个功能；它可以是超链接的源或目标。作为源锚点时，<a> 标签具有 href 属性；作为目标锚点时，它具有 id 属性或 name 属性。源锚点可以直接指向内部或外部 HTML 页面，或指向页面内的目标锚点。直接指向 HTML 页面时不需要目标锚点；仅需要目标锚点来标识页面内的特定位置。在本书中，源锚点和目标锚点的术语按此处定义使用。

在 Flare 中，引用内部目标（即同一网站上的目标）的源锚点可以替换为 Flare 交叉引用。创建指向目标锚点的交叉引用时，必须在目标锚点上使用 name 属性，而不是 id 属性。

### 自动同步

Flare 的自动同步功能将导入的文件与其原始源关联，并在 Flare 每次生成输出时重新导入这些文件。通过 Flare UI 导入文件时，Flare 会提供此选项。

### 书签

Flare 书签是一个目标锚点。使用带有 name 属性的 HTML <a> 标签创建书签。使用 <MadCap:xref> 标签（交叉引用）链接到书签。使用 <MadCap:xref> 而非普通超链接的优势在于，与超链接不同，Flare 会动态确定交叉引用的文本，使用书签处的文本。如果更改该文本，Flare 会自动更新交叉引用的文本。

您可以创建指向任何主题页面的 <MadCap:xref> 交叉引用。但是，要创建指向页面内特定位置的 <MadCap:xref>，该位置必须有一个书签。使用 Flare 12 UI 创建交叉引用时，如果书签不存在，Flare 会创建一个。对于早期版本，或使用脚本创建交叉引用时，必须先创建书签。

对于 PDF 输出，Flare 提供在 PDF 输出中包含指向书签的链接的选项。如果选择此选项，书签将显示为 Adobe Acrobat Reader 左侧边栏中的可点击链接，与 TOC 项一起。

### 层叠样式表

