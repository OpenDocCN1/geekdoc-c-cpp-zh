
可能会发现示例 9.1“用于从文件列表生成 Flare TOC 的脚本”很有用。此脚本创建与默认 TOC 类似的 TOC，但它使用标题标签作为 TOC 标题。

### 6.2. 从 HTML ToC 创建 Flare TOC

示例 6.3 中的脚本从 HTML ToC 创建一个 Flare TOC 文件（例如示例 6.2 中所示的 ToC）。它也适用于使用 <ol> 标签或 <dl> 标签创建的 ToC。该脚本接受一个参数：包含 ToC 的文件名。

此脚本使用文件中找到的第一个列表创建 Flare TOC。它会忽略列表外的任何内容。该脚本可以处理任何列表类型、任意深度的嵌套列表，子列表也可以是任何类型；它们不需要与外部列表的类型匹配。

示例 6.3 – 创建 Flare TOC 的脚本

```php
<?php
/**
* Convert HTML ToC to Flare ToC.
* Your TOC can be an ordered, unordered, or data list.
* @param string $argv[1] File with the TOC list
*/
if ($argc != 2) {
echo "Incorrect number of parameters.";
exit(1);
}
$source = $argv[1]; // file with the toc
$filename = "myimport.fltoc";
$doc = new DOMDocument();
$doc->load($source);
$new_doc = new DOMDocument();
$new_doc->formatOutput = true;
makeRoot($new_doc);
$xpath = new DOMXPath($doc);
$ns = $doc->documentElement->namespaceURI;
if($ns) {
//check for all list types
$xpath->registerNamespace("ns", $ns);
$elements = $xpath->query("/*[self::ns:ul or self::ns:ol or self::ns:dl]");
} else {
$elements = $xpath->query("/*[self::ul or self::ol or self::dl]");
}
//only the first element is of interest
$node = $elements->item(0);
if (! $node) {
exit("ToC element not found.");
}
createFlareXML($node, $new_doc, $new_doc->documentElement);
$new_doc->save($filename);
//end main
}

/**
 * Create the root node of the Flare
 * document.
 * @param DOMDocument $new_doc The new TOC file
 */
function makeRoot($new_doc) {
    //create document with CaptulpToc root
    $root = $new_doc->createElement('CaptulpToc');
    //create root node
    $root->setAttribute("Version","1");
    $new_doc->appendChild($root);
    return;
}

/**
 * Convert to a Flare TOC. The list type of
 * the HTML must be ul, ol or dl.
 * Invoke recursively.
 * @param DOMNode $node The current HTML node
 * @param DOMDocument $new_doc The Flare HTML TOC XML file
 * @param DOMNode $parent Where to attach new nodes
 */
function createFlareXML($node, $new_doc, $parent){
    foreach ($node->childNodes as $n) {
        $type = $n->nodeName;
        switch ($type) {
            case "dl":
            case "ul":
            case "ol":
                //must be a sublevel so reset parent
                $p = $parent->lastChild;
                createFlareXML($n, $new_doc, $p);
                break;

            case "a":
                //where all the info is
                $href = $n->getAttribute("href");
                $title = trim($n->nodeValue);
                $entry = $new_doc->createElement('TocEntry');
                //set attributes
                $entry->setAttribute("Title", $title );
                //use getcwd() for current directory
                $dir = basename(getcwd());
                $entry->setAttribute("Link", "/Content/$dir/" . $href );
                if($parent == $new_doc->documentElement) {
                    $entry->setAttribute("BreakType", "chapter" );
                }
                //append new node
                $parent->appendChild($entry);
                break;

            default: //just call again for other tags
                if($n->hasChildNodes()) {
                    createFlareXML($n, $new_doc, $parent);
                }
        }
    }
}
?>
```

- 1. 检查参数的数量。第一个参数 ($argv[0]) 始终是包含脚本的文件名，因此您需要检查两个参数，而不是一个。

- 2. 此参数是包含 ToC 的文件的名称。未验证此参数，因此如果参数不正确，此脚本将失败。

- 3. createFlareXML 函数执行所有工作。首次调用时，参数为：ToC 的顶级 HTML 节点、表示正在创建的 Flare TOC 文件的新创建的文档对象模型 (DOM) 文档，以及 DOM 中的根节点，它将作为 TOC 条目的父节点。

- 4. 最初，父节点是新文档的根节点。当函数遇到任何类型的嵌套列表时，它会重置父节点并递归调用自身。

- 5. 当函数遇到 <a> 标签时，它会创建一个 <TocEntry> 并从 href 属性复制 URL。该脚本假设输入文件是独立的 ToC，并且所有引用都指向其他文件。因此，指向与 ToC 位于同一文件中的锚点的引用将不起作用。

- 6. <a> 标签的文本将成为 TOC 条目的 Title。如果此文本包含标题以外的信息 – 例如元素类型和编号，如第 6 章 – 则您可能希望在运行此脚本之前删除此类标识符。如果您使用的是 Flare 2017，可以通过将 Title 属性设置为系统变量而非文本值来完全避免此问题（有关详细信息，请参阅第 6.3 节“Flare 2017 中的 TOC 和系统变量”）。

- 7. 此行确定运行此脚本所在目录的名称。将 HTML 目录导入 Flare 时，Flare 会将该目录作为 Content 下的子目录复制。以下行基于以下假设生成 Link 属性：您的文件位于该子目录中，并且您在那里运行脚本。

- 8. 如果您计划创建打印输出，则对于父节点为根节点的 TOC 条目，将 `BreakType` 属性设置为 `chapter` 很有用。此类标识的条目将始终在新页面上开始。如果您不创建打印输出，此属性不会造成任何危害。

- 9. 忽略其他节点并递归调用函数，除非当前节点没有子节点。例如，如果您的 `<a>` 标签包装在 `<span>` 标签中，则 `<span>` 标签将在此处的默认情况中被捕获并忽略。

此脚本将输出放置在运行脚本的目录中名为 `myimport.fltoc` 的文件中。将文件传输到 Flare 项目时，请将此文件复制到 `Project\TOCs` 目录（有关详细信息，请参阅第 9.1 节“更新 TOC 文件”）。

### 警告

如果任何 TOC 条目指向使用 `id` 属性而非 `name` 属性的锚点，则它们将不起作用。要解决此问题，请参阅第 5.5 节“添加书签”。

### 6.3. Flare 2017 中的 TOC 和系统变量

在 Flare 2017 中添加的功能中，“主题标题与 TOC 条目同步”对本书最为重要。此功能允许您使用系统变量设置 TOC 条目的标签。这会自动将主题的标题或标题与 TOC 编辑器中的描述同步。在 Flare 2017 之前，如果您更改了主题的标题或标题，并且希望两者匹配，则必须在 TOC 编辑器中手动更改标签。

#### 6.3.1. 将 TOC 条目设置为系统变量

Flare TOC 编辑器中显示的主题描述由该主题属性窗口中的标签字段值确定。要设置该值，请打开 TOC 编辑器并双击要更改的主题。您应该会看到类似图 6.1 的内容：

图 6.1 – 设置标签属性

![](img/778bbca9afe8715a0e53d695f3ecc4ce_53_0.png)

您可以将此值设置为字符串或变量。要将其设置为变量，请单击标签文本框右侧的图标。这将打开一个显示系统变量的窗口。您可以选择任何系统变量，但在此上下文中有意义的变量如下：

- LinkedTitle: `<title>` 元素的值
- LinkedHeader: 主题文件中的顶级标题
- LinkedFile: 主题文件名

如果将标签设置为变量 `LinkedTitle`，Flare 使用与将主题拖放到 TOC 时相同的过程来分配值。也就是说，如果 `<head>` 中存在 `<title>` 标签，Flare 将使用该值。如果不存在，它将使用第一个顶级标题的值。如果既没有标题也没有 `<title>`，Flare 将使用不带扩展名的文件名。在早期版本中，一旦设置了初始值，您就必须手动更改它；使用 Flare 2017 时，当您将标签设置为系统变量时，Flare 每次显示标签时都会重新计算该值。

如果将标签设置为变量 `LinkedHeader`，Flare 将使用主题中第一个标题标签的值。如果没有标题标签，Flare 将使用不带扩展名的文件名。

由于主题的标题不易查看，并且主题通常没有 `<title>`，我建议使用 `LinkedHeader` 变量。将标签设置为该变量可让 Flare 用户轻松将 TOC 条目与相应的主题文件匹配。

要直接在 `.fltoc` 文件的 `<TocEntry>` 标签中使用此功能，请按示例 6.4 所示设置 `Title` 属性：

示例 6.4 – 使用变量设置 `<TocEntry>` 的 `Title` 属性

```
<TocEntry
    Title="[%=System.LinkedHeader%]"
    Link="/Content/intro.htm"
    BreakType="chapter"
    PageNumberReset="reset"
    ...
    PageNumberFormat="decimal" />
```

您可能希望调整任何创建 `.fltoc` 文件的脚本（例如示例 6.3），以使用此功能。

### 6.4. 使用 xmllint 验证 TOC 文件

您可以从 Flare 界面验证 Flare TOC 文件（有关详细信息，请参阅第 9.6.1 节“使用项目分析”），脚本将告知您输入的 HTML ToC 文件是否有效。
