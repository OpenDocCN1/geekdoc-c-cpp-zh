

```
Type="WebHelp2"
Destinations=""
GlossaryTermConversion="marked"
ConditionTagExpression="include[&quot;General.Audience A&quot; or Ge
InsertMOTW="true"
AliasFile="Project/Advanced/AliasFile.flali"
EnableSitemap="false"
IncludeStopWords="true"
GenerateWebSafeImages="true"
WebSafeFileExtension="png"
MasterPage="/Content/Resources/MasterPages/MasterPage.flmsp"
Skin="/Project/Skins/LightGrey.flskn"
conditions="General.online,General.Audience A"
MasterStylesheet="/Content/Resources/StyleSheets/flare.css">
</CatapultTarget>
```

MasterStylesheet 属性指定此目标的 CSS 文件。

要将 CSS 文件与项目（而非目标）关联，打开 Project Organizer，右键单击 **项目** 文件夹，然后打开项目属性。在 Defaults 选项卡中，从 Master Stylesheet 下拉框中选择 CSS 文件。您也可以通过设置项目文件的 MasterStylesheet 属性（如示例 9.4 所示）将 CSS 文件与项目关联。

### 示例 9.4 – 项目文件

```
<?xml version="1.0" encoding="utf-8"?>
<CatapultProject Version="1" xml:lang="en-us"
MasterStylesheet="/Content/Resources/StyleSheets/flare.css"/>
```

## 9.4. 检查链接

您导入的 HTML 文件可能包含指向外部 URL、本地页面以及页面内锚点的链接。Flare 项目分析功能可让您轻松检查本地链接（参见第 9.6.1 节，“使用项目分析”）。

本节所述脚本（示例 9.5）提供了可帮助您完成导入到 Flare 的附加信息。它会遍历目录中的所有 HTML 文件，并创建一个 HTML 文件（_urls.html），显示以下类型的链接：

- 外部链接。
- 现有链接，可转换为 Flare *交叉引用*。
- 现有目标锚点，可转换为 *书签*。
- 现有链接，可转换为术语表参考。

示例 9.5 的输出文件会用阴影背景突出显示指向本地文件的链接——这些链接是转换为交叉引用的候选项。没有文本的链接（例如图像链接）会用标记 (non-text) 标识；非文本链接无法转换为 Flare 交叉引用。找到内容中的各种链接类型后，您可以完成所需的任何转换。有关检查和转换链接的讨论，请参见第 9.4.1 节，“检查和转换链接”。

### 示例 9.5 – 验证和识别链接的脚本

```php
<?php
/**
 * Search for all href links and extract the URLs
 * for all files in the current directory.
 * Output file is _urls.html
 * © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
 */
//fix line number bug
define('XML_PARSE_BIG_LINES', 4194304);
error_reporting(E_ERROR);
$dest = "_urls.html";
$schemes = Array ("http", "https", "ftp", "mailto", "file", "javascript");
$s = "style=\"font-family: Courier;\">";
$contents = "<html><body $s><h1>Source Anchors</h1>";
//find all HTML files in the current directory
foreach (glob("./*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $d = new DOMDocument();
    // load file
    $d->load($file);
    $xp = new DOMXPath($d);
    $ns = $d->documentElement->namespaceURI;
    if ($ns){
    $xp->registerNamespace("ns", $ns);
    //find all anchors
    $nodelist = $xp->query('//ns:a[@href]');
    } else {
    $nodelist = $xp->query('//a[@href]');
    }
    //loop through list here
    if ($nodelist->item(0)) {
    $message = "Extracting links from " . $file;
    $length = strlen($message);
    $contents .= "\n<br ><p>" . $message . "</p>\n";
    $contents .= "<p>" . str_repeat("-", $length) . "</p>\n";
    foreach ($nodelist as $single) {
    $href = $single->getAttribute('href');
    $scheme = parse_url($href, PHP_URL_SCHEME);
    $span = "<span>";
    if (in_array($scheme, $schemes) &&
    trim($single->textContent) != "") {
    $span = "<span style=\"background-color: #ccccb3\">";
    }
    $nt = "";
    if (trim($single->textContent) == ""){
    $nt = "(non-text)";
    }
    //check for internal reference and add page
    //so that it can be validated
    if (substr($href, 0, 1) == "#") {
      $href = $file . $href;
    }
    $contents .= "<p> line: " . $single->getLineNo() . "\n\t";
    $contents .= "<span><a href='" . $href . "'>" .
      $href . "</a></span><p>\n";
    }
    }
}
$contents .="</body></html>";
file_put_contents($dest, $contents);
/*exec("firefox $dest");*/
```

- 除了致命运行时错误外，关闭所有错误报告。这会抑制关于页面中嵌入的 MadCap 标签的警告消息。注释掉此行以查看所有消息。

- 搜索源锚点（包含 href 属性的 <a> 标签）。

- 识别本地链接，这些链接不会包含 $schemes 数组中列出的方案。此代码会为本地链接添加阴影背景，以将其标识为转换为 Flare 交叉引用的候选项。任何指向术语表页面的本地链接都是转换为 <MadCap:glossaryTerm> 链接的候选项。

- 如果内部链接没有文本内容，则无法将其转换为交叉引用。此代码使用标记 (non-text) 标识此类链接。

- 将文件名添加到指向同一文件中锚点的任何链接。这样，您在浏览器中打开脚本输出页面时即可验证链接。

- 取消注释此行以在 Web 浏览器中自动打开目标文件。您可能需要调整命令名称以匹配您的浏览器。

您可以通过将输出文件 (_urls.html) 加载到浏览器中来查看结果。您应该会看到类似于示例 9.6 的输出：

### 示例 9.6 – 示例 9.5 脚本的示例输出

```
...
Extracting links from myfile.html
--------------------------------
line: 38 http://www.princexml.com
line: 327 no_wizard.pdf.html
line: 335 (non-text) about.file.html#proto10
...
```

## 9.4.1. 检查和转换链接

_urls.html 中的链接是活动的，因此您可以通过在浏览器中单击它们来检查链接。您也可以使用链接检查器，例如 Firefox LinkChecker 扩展。

如果您有指向 HTML 术语表的链接并希望将其转换为 Flare 术语表参考（<MadCap:glossaryTerm> 标签），可以使用第 7.5 节，“创建 <MadCap:glossaryTerm> 标签”中所示的脚本。在运行其他链接转换脚本之前运行此脚本，因为那些脚本会将任何本地链接转换为交叉引用，包括 HTML 术语表链接。

转换术语表链接后，您可以使用第 9.5 节，“将内部链接转换为交叉引用”中的脚本，将指向其他内部页面的链接转换为 Flare 交叉引用，该脚本可将内部链接转换为 Flare 交叉引用。但是，首先需要考虑两个重要事项：

- 如果要从指向目标锚点的链接创建 Flare 交叉引用，必须确保这些锚点是 Flare 书签，这意味着它们必须具有 name 属性。第 5.5 节，“添加书签”中的脚本会向任何尚未具有 name 属性的目标锚点添加 name 属性。

- Flare 会从目标处的文本生成交叉引用的链接文本。对于指向文件顶部的链接，这效果很好。但是，对于指向锚点的链接，锚点处的文本可能是任何内容，包括长文本块。因此，您应检查目标锚点，以确保关联的文本适当。

## 9.5. 将内部链接转换为交叉引用

Flare 交叉引用的功能类似于超链接，但只能指向当前项目中的页面或 Flare 书签。示例 9.7 中的脚本会替换 HTML 超链接交叉引用，例如以下内容：

```
<a href="report.codes.html#table.codes" title="Codes Table">Codes Table</a>
```

从此超链接创建的 Flare 代码如下：

```
<MadCap:xref href="report.codes.html#table.codes">"Codes Table"</MadCap:xref>
```

示例 9.7 使用与第 7.5 节，“创建 <MadCap:glossaryTerm> 标签”中相同的技术来识别源锚点。但是，此脚本不会仅选择指向 HTML 术语表文件中锚点的链接，而是选择所有本地源锚点：即 `href` 属性不包含 URI 方案的那些锚点。您还可以选择让脚本选择所有本地链接或仅选择没有锚点的链接。

### 示例 9.7 – 创建交叉引用的脚本

```php
<?php
/**
 * Replace hrefs with xrefs. This script
 * converts any internal hrefs:
 * <a href="page">"Text"</a>
 * to:
 * <MadCap:xref href="page">"Text"</MadCap:xref>
 * © 2017 Moneris Solutions Corporation, CC-BY-NC -SA 4.0
 */
$schemes = Array ("http", "https", "ftp", "mailto", "file", "javascript");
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
    if ($elements->item(0)) {
        foreach ($elements as $node) {
            $href = $node->getAttribute("href");
            //ignore external links
            $scheme = parse_url($href, PHP_URL_SCHEME);
            //exclude any anchors as well since they won't
            //necessarily work
            if (!in_array($scheme, $schemes))
            /*if (!in_array($scheme, $schemes) &&
            (strpos($href, "#") === false) ) */
            if ($node->textContent != "") {
                $xref = $d->createElement('MadCap:xref', $node->nodeValue);
                //set attribute
                $xref->setAttribute("href", $href);
                $parent = $node->parentNode;
                $parent->replaceChild($xref, $node);
                $changed = true;
            }
        }
    }
}
```

