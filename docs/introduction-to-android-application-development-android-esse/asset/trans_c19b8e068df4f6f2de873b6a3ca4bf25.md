

![](img/931f28a06e14c31e8292242490ebd567_152_0.png)

图 6.1 Android Studio 编辑器中的字符串资源文件示例 (XML)。

现在你的 strings.xml 资源文件中已有多种类型的资源，其内容大致如下：

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">ResourceRoundup</string>
    <string
        name="hello">Hello World, ResourceRoundupActivity</string>
    <string name="prettyTextColor">#ff0000</string>
    <dimen name="textPointSize">14pt</dimen>
    <drawable name="redDrawable">#F00</drawable>
</resources>
```

保存 strings.xml 资源文件。Android Studio 会在你的项目中自动生成 R.java 文件，其中包含相应的资源 ID，从而使你在资源编译进项目后能以编程方式访问这些资源。你可以通过将 Android Studio 项目标签页的 Active Tool Window 切换到 Project Files 选项来导航到 R.java 文件。然后展开 app 文件夹，使 build 文件夹可见。再进一步展开 r/build，最后展开 com/introtoandroid/samples/resourcearound，即可看到 R.java 文件列表（见图 6.2）。

![](img/931f28a06e14c31e8292242490ebd567_153_0.png)

图 6.2 在 Android Studio 中显示 R.java 文件。

双击打开 R.java 文件，其内容大致如下：

```
package com.introtoandroid.resourcearound;
public final class R {
    public static final class attr {
    }

    public static final class color {
        public static final int prettyTextColor=0x7f050000;
    }

    public static final class dimen {
        public static final int textPointSize=0x7f060000;
    }

    public static final class drawable {
        public static final int icon=0x7f020000;
        public static final int redDrawable=0x7f020001;
    }

    public static final class layout {
        public static final int main=0x7f030000;
    }

    public static final class string {
        public static final int app_name=0x7f040000;
        public static final int hello=0x7f040001;
    }
}
```

现在你可以在代码中自由使用这些资源。如果你导航到 ResourceRoundupActivity.java 源文件，可以添加一些行来检索资源并处理它们，如下所示：

```
String myString = getResources().getString(R.string.hello);
int myColor = ContextCompat.getColor(context, R.color.prettyTextColor);
float myDimen = getResources().getDimension(R.dimen.textPointSize);
ColorDrawable myDraw = (ColorDrawable) ContextCompat.getDrawable(R.drawable.redDrawable);
```

如果我们返回 strings.xml 文件，可以通过添加以下 XML 元素将字符串数组添加到资源列表中：

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
<string name="app_name">Use Some Resources</string>
<string name="hello">Hello World, UseSomeResources</string>
<color name="prettyTextColor">#ff0000</color>
<dimen name="textPointSize">14dip</dimen>
<drawable name="redDrawable">#f00</drawable>
<string-array name="flavors">
<item>Vanilla</item>
<item>Chocolate</item>
<item>Strawberry</item>
</string-array>
</resources>
```

保存 strings.xml 文件后，名为 flavors 的字符串数组即可在源文件 R.java 中使用，因此你可以在 ResourceRoundupActivity.java 中以编程方式使用它，如下所示：

```
String[] aFlavors =
getResources().getStringArray(R.array.flavors);
```

现在你已经大致了解如何使用 Android Studio 编辑器添加简单资源，但可作为资源添加的数据类型有很多种。将不同类型的资源存储在不同文件中是一种常见做法。例如，你可能将字符串存储在 res/values/strings.xml 中，但将 prettyTextColor 颜色资源存储在 res/values/colors.xml 中，将 textPointSize 尺寸资源存储在 res/values/dimens.xml 中。重新组织资源目录层次结构中资源的存放位置，不会更改资源名称或之前用于以编程方式访问资源的代码。
现在让我们仔细看看如何将一些最常见的资源类型添加到 Android 应用程序中。

## 使用不同类型的资源

在本节中，我们将介绍 Android 应用程序可用的特定资源类型、它们在项目文件中的定义方式，以及如何以编程方式访问此资源数据。对于每种资源类型，你将了解可以存储的值的类型及其格式。

## 使用字符串资源

字符串资源是开发者可用的最简单的资源类型之一。字符串资源可用于在表单视图中显示文本标签和帮助文本。默认情况下，应用程序名称也作为字符串资源存储。

字符串资源在 res/values 项目目录下的 XML 中定义，并在构建时编译到应用程序包中。所有带有撇号或单直引号的字符串都需要转义或用双直引号括起来。表 6.3 中展示了一些格式良好的字符串值示例。

你可以通过双击文件并在 Android Studio 编辑器中打开它来编辑 XML。保存文件后，资源标识符会自动添加到你的 R.java 类文件中。

字符串值使用 <string> 标签进行适当标记，表示名称/值对。name 属性是你以编程方式引用特定字符串的方式，因此请明智地命名这些资源。

| 字符串资源值 | 显示为 |
| :--- | :--- |
| Hello, World | Hello, World |
| "User's Full Name:" | User's Full Name: |
| User's Full Name: | User's Full Name: |
| She said, "Hi." | She said, "Hi." |
| She's busy but she said, "Hi." | She's busy but she said, "Hi." |

以下是字符串资源文件 res/values/strings.xml 的示例：

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Resource Viewer</string>
    <string name="test_string">Testing 1,2,3</string>
    <string name="test_string2">Testing 4 5,6</string>
</resources>
```

## 加粗、斜体和下划线字符串

你还可以向字符串资源添加三种 HTML 样式的属性：加粗、斜体和下划线。分别使用 <b>、<i> 和 <u> 标签指定样式；例如：

```
<string
    name="text"><b>Bold</b>,<i>Italic</i>,<u>Line</u></string>
```

## 将字符串资源用作格式字符串

你可以创建格式字符串，但如果这样做，需要转义所有加粗、斜体和下划线标签。例如，此文本显示分数以及“胜”或“负”字符串：

```
<string name="winLose">Score: %1$d of %2$s! You %3$s.</string>
```

如果要在此格式字符串中包含加粗、斜体或下划线，需要转义格式标签。例如，如果要将末尾的“胜”或“负”字符串斜体化，你的资源将如下所示：

```
<string name="winLoseStyled">
    Score: %1$d of %2$s! You <i>%3$s</i>.</string>
```

## 注意

熟悉 XML 的人会将其识别为标准 XML 转义。确实，仅此而已。解析标准 XML 转义字符集后，字符串将随格式标签一起被解释。与任何 XML 文档一样，你还需要转义单引号（' 是 &apos;）、双引号（" 是 &quot;）和和号（& 是 &amp;）。

## 以编程方式使用字符串资源

如前本章所示，在代码中访问字符串资源非常简单。你可以通过两种主要方式访问字符串资源。

以下代码访问你的应用程序中名为 hello 的字符串资源，仅返回 String。所有 HTML 样式的属性（加粗、斜体和下划线）都会从字符串中剥离。

```
String myStrHello =
    getResources().getString(R.string.hello);
```

你也可以使用此替代方法访问 String 并保留格式：

```
CharSequence myBoldStr =
    getResources().getText(R.string.boldhello);
```

要加载格式 String，需要确保任何格式变量都已正确转义。一种方法是使用 TextUtils (android.text.TextUtils) 类的 htmlEncode() 方法：

```
String mySimpleWinString;
mySimpleWinString =
    getResources().getString(R.string.winLose);
String escapedWin = TextUtils.htmlEncode(mySimpleWinString);
String resultText = String.format(mySimpleWinString, 5, 5, escapedWin);
```

resultText 变量中的结果文本为

分数：5 分，共 5 分！你赢了。

现在，如果此格式字符串中带有样式，如前述字符串资源 winLoseStyled，则需要采取更多步骤来处理转义的斜体标签。为此，你可能需要使用 html 类 (android.text.Html) 的 fromHtml() 方法，如下所示：

```
String myStyledWinString;
myStyledWinString =
    getResources().getString(R.string.winLoseStyled);
String escapedWin = TextUtils.htmlEncode(myStyledWinString);
String resultText =
    String.format(myStyledWinString, 5, 5, escapedWin);
CharSequence styledResults = Html.fromHtml(resultText);
```

styledResults 变量中的结果文本为

分数：5 分，共 5 分！你 <i>赢了</i>。

然后，可以在用户界面控件（如 TextView 对象）中使用此变量 styledResults，其中样式文本将正确显示。

