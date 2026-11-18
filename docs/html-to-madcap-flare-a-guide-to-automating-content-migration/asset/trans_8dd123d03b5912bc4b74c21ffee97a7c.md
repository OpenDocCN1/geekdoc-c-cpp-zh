
此属性指向TOC文件的相对路径，例如：/Project/TOCs/myfile.fltoc。项目文件位于项目的根目录中，在Flare UI中不可见。因此，要手动编辑其内容，您需要在Flare之外操作。

要将TOC设置为目标的主TOC，请打开项目组织器窗口，展开Targets文件夹，双击所需目标以打开目标编辑器。转到常规选项卡，并从主TOC下拉框中选择一个TOC。

从XML角度看，与目标关联的TOC由MasterToc属性控制。但是，在这种情况下，MasterToc是目标文件（扩展名.fltar）上<CaptureTarget>标记的一个属性，该文件位于Project\Targets目录中。要手动将TOC与目标关联，请将MasterToc属性的值设置为.fltoc文件的相对路径。您可以通过Flare界面或从Windows资源管理器在外部编辑器中打开此文件。有关示例目标文件，请参见示例9.3。

### 9.1.1. 更新同步文件的TOC文件

当您使用自动同步功能时，每次生成输出时，Flare都会创建一个新的TOC文件。即使您已删除原始默认TOC文件，也会发生这种情况。Flare会重新创建TOC文件，以确保包含任何新文件。

如果默认的自动生成的TOC文件满足您的需求，这很方便。但是，如果自动生成的TOC不合适，并且您希望避免每次Flare自动同步时都手动重新创建TOC，则可以通过使用脚本来绕过此问题。

示例9.1中的脚本按文件名字母顺序创建Flare TOC文件——您可以修改脚本以更改此行为。但是，与自动生成的TOC文件不同，此脚本生成的TOC使用文件中的第一个标题（<h1>、<h2>或< h3>）为每个条目设置标题。该脚本创建一个名为file_list.fltoc的文件，其中包含运行脚本所在目录中每个文件的条目。然后将此文件复制到Project\TOCs目录。

### 示例9.1 – 从文件列表创建Flare TOC的脚本

```php
<?php
/**
* Build a TOC from a file list. Create the TOC in
* alphabetical order, but create the title from the first heading.
*/
error_reporting(E_ERROR);
$FlareDOM = new DOMDocument();
$FlareDOM->formatOutput = true;
makeRoot($FlareDOM);
//find all HTML files in the current directory
foreach (glob("*.*.{xhtml,html,htm}", GLOB_BRACE) as $file) {
    $d = new DOMDocument();
    $d->load($file);
    $xpath = new DOMXPath($d);
    $file = basename($file);
    $ns = $d->documentElement->namespaceURI;
    if ($ns) {
        $xpath->registerNamespace("ns", $ns);
        $query = "//*[self::ns:h1 or self::ns:h2 or self::ns:h3]";
    } else {
        $query = "//*[self::h1 or self::h2 or self::h3]";
    }
    $elements = $xpath->query($query);
    if ($elements->item(0)) {
        $title = trim($elements->item(0)->nodeValue);
        $entry = createEntry($FlareDOM, $file, $title);
        appendEntry($FlareDOM, $entry);
    } else {
        echo "Missed file " . $file;
    }
}

$dest = "file_list.fltoc";
$FlareDOM->save($dest);
exit(0);
//end main
/**
 * Create the root node of the Flare
 * @param DOMDocument $doc The new TOC file
 */
function makeRoot($doc) {
    //create document with CatapultToc root
    $root = $doc->createElement('CatapultToc');
    //create root node
    $root->setAttribute("Version", "1");
    $doc->appendChild($root);
    return;
}
/**
 * Create a Flare TOC TocEntry
 * @param DOMDocument $doc The new TOC file
 * @param string      $file The file name
 * @param string      $title The title to use
 * @return DOMNode    The newly created TocEntry
 */
function createEntry($doc, $file, $title) {
    $entry = $doc->createElement('TocEntry');
    $entry->setAttribute("Title", $title);
    //use getcwd() for current directory
    $dir = basename(getcwd());
    $entry->setAttribute("Link", "/Content/$dir/$file");
    return $entry;
}
/**
 * Add a Toc Entry to a CatapultToc
 * @param DOMDocument $doc The new TOC file
 * @param DOMNode     $entry The TocEntry node
 */
function appendEntry($doc, $entry) {
// This simply appends the $entry. Implement logic
// to change this.
// $doc->documentElement->appendChild($entry);
}
?>
```

- ① 此查询查找文件中的第一个标题标记（<h1>、<h2>或< h3>）。
- ② 如果您使用的是Flare 2017，则无需为Title属性查找标题标记。只需将标题设置为系统变量，例如[%System.LinkedHeader%]。有关更多信息，请参见第6.3节，“Flare 2017中的TOC和系统变量”。
- ③ 此代码假设当前目录位于（或将位于）Contents目录下，并相应地设置Link属性。
- ④ 此函数将TOC条目追加到输出。在实践中，这意味着条目将按文件名字母顺序排序。如果您需要不同的顺序，可以在此处或在调用此函数的foreach循环中实现不同的逻辑。

## 警告

如果您为自动同步的文件创建自己的TOC，则需要删除自动生成的TOC文件，或确保Flare不使用它。

## 9.2. 术语表文件

Flare为每个新项目创建一个名为Glossary的默认术语表文件。您可以在项目组织器的术语表文件夹中找到此文件。您可以右键单击它并选择删除选项，或使用Windows资源管理器来删除此文件。

要将术语表文件添加到项目，请将其复制到Project\Glossaries目录。如果您已删除默认术语表，则新术语表会自动成为默认术语表。

要将术语表与目标关联，请通过双击目标从项目组织器窗口打开目标编辑器。选择术语表选项卡，您应该会看到类似图9.1中的面板。

## 图9.1 – 目标和术语表

![](img/778bbca9afe8715a0e53d695f3ecc4ce_89_0.png)

项目中的任何术语表文件都会显示在术语表文件列表中。单击术语表名称旁边的复选框以选择或取消选择该术语表。术语表转换标题下的按钮允许您选择希望Flare如何处理术语表术语。如第7章所述，您可以让Flare自动创建指向术语表术语的链接（首次出现或所有出现），或使用使用<MadCap:glossaryTerm>标记标记的术语。第7章详细描述了这些选项。

### 示例9.2 – 将术语表与目标文件关联

```xml
<?xml version="1.0" encoding="utf-8"?>
<CatapultTarget
  ...
  skin="/Project/Skins/HTML5 - Tripane.flskn"
  GlossaryTermConversion="marked">
<Glossaries>
  <Glossary
    Link="/Project/Glossaries/myglossary.flglo" />
</Glossaries>
</CatapultTarget>
```

Flare会在相应的目标文件（.fltar）中记录您的选择，该文件位于Project\Targets目录中。示例9.2显示了如果您选择了仅转换标记的术语选项，此文件的外观。

术语表出现在`<Glossaries>`元素内部，并由`Link`属性标识。在[示例9.2]中，`GlossaryTermConversion`属性设置为`marked`，这意味着Flare将激活由`<MadCap:glossaryTerm>`标记标识的术语表超链接。每个链接的行为取决于链接所指向的术语表条目的`TermClass`属性的值。有关此属性的描述，请参见[第7章]。

### 9.2.1. 术语表文件和皮肤

任何HTML目标都必须有一个皮肤。皮肤XML文件的扩展名为`.flskn`，位于`Project\Skins`目录中。默认情况下，Flare 12使用“HTML5 - 顶部导航”皮肤。您可以从目标编辑器的皮肤选项卡更改皮肤。您也可以通过编辑目标文件的`Skin`属性来更改皮肤。（参见[示例9.2]。）

您还应确保所选的皮肤显示术语表。要检查，请通过双击从项目组织器窗口打开皮肤。选择常规选项卡，并检查功能框中找到的术语表复选框。选择此选项后，Flare会将值`Glossary`添加到`<CatapultSkin>`元素的`Tabs`属性上。`Tabs`属性包含一个逗号分隔的值列表，告诉Flare在皮肤中显示哪些选项卡。请参见[示例12.4，“`<CatapultSkin>`元素”]，了解显示术语表选项卡的皮肤文件示例。

## 9.3. 资源文件

Flare允许您在导入HTML文件时导入资源文件，例如图像和CSS文件。根据您选择的选项，Flare要么保留原始项目结构，要么将资源移动到`Resources`目录，并调整导入的HTML中对这些资源的引用。

虽然让Flare导入某些资源（例如图像文件）是有意义的，但在大多数情况下，您应该删除嵌入式CSS和指向CSS文件的链接，改用Flare的CSS功能。如[第4章]中所述，您可以将主样式表与项目或目标关联。为此，请将CSS文件复制到`Contents\Resources`目录下的`Stylesheets`目录。然后，要将该文件设置为目标级主样式表，请打开目标编辑器，右键单击目标文件，并选择常规选项卡。从主样式表下拉框中，选择要使用的CSS文件。您也可以通过设置`MasterStylesheet`属性（如[示例9.3]所示）将CSS文件与目标关联。

### 示例9.3 – HTML5 CatapultTarget文件

```xml
<?xml version="1.0" encoding="utf-8"?>
<CatapultTarget
Version="2"
Comment="HTML5 Output"
```
