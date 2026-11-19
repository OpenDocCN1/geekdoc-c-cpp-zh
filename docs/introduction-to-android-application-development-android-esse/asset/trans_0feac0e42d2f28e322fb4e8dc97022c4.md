

与字符串和整型数组类似，你可以使用 <array> 标签配合子级 <item> 标签创建任何类型资源的数组，为数组中的每个资源定义一个条目。随后，你可以使用 Resources 类的 obtainTypedArray() 方法加载各类杂项资源数组。类型化数组资源通常用于通过单次调用分组和加载一组可绘制资源。有关详细信息，请参阅 Android SDK 文档中关于类型化数组资源的部分。

## 使用布局

就像 Web 设计师使用 HTML 一样，用户界面设计师可以使用 XML 来定义 Android 应用程序的屏幕元素和布局。布局 XML 资源是许多不同资源汇聚在一起，以形成 Android 应用程序屏幕定义的地方。布局资源文件位于 res/layout/ 目录中，并在构建时编译到应用程序包中。布局文件可能包含许多用户界面控件，并定义整个屏幕的布局或描述在其他布局中使用的自定义控件。

以下是一个布局文件（res/layout/activity_simple_resource_view.xml）的简单示例，它设置屏幕的背景颜色并在屏幕中间显示文本（参见图 6.3）。

显示此屏幕的 activity_simple_resource_view.xml 布局文件引用了许多其他资源，包括颜色、字符串和尺寸值，这些资源均已在 strings.xml、styles.xml、colors.xml 和 dims.xml 资源文件中定义。屏幕背景颜色的颜色资源以及 TextView 控件的颜色、字符串和文本大小资源如下：

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/background_color">
    <TextView
        android:id="@+id/TextView01"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:text="@string/test_string"
        android:textColor="@color/text_color"
        android:gravity="center"
        android:textSize="@dimen/text_size" />
</LinearLayout>
```

![](img/931f28a06e14c31e8292242490ebd567_176_0.png)

图 6.3 activity_simple_resource_view.xml 布局文件在模拟器中的显示效果。

前面的布局描述了屏幕上的所有可视元素。在此示例中，LinearLayout 控件用作其他用户界面控件的容器——这里是一个显示一行文本的单个 TextView。

> **提示**
> 
> 你可以将常见的布局定义封装在各自的 XML 文件中，然后使用 `<include>` 标签将这些布局包含在其他布局文件中。例如，你可以使用以下 `<include>` 标签将另一个名为 `res/layout/mygreenrect.xml` 的布局文件包含在 `activity_resource_roundup.xml` 布局定义中：

```
<include layout="@layout/mygreenrect"/>
```

## 在 Android Studio 中设计布局

可以使用资源编辑器功能在 Android Studio 中设计和预览布局（参见图 6.4）。如果你单击项目文件 res/layout/activity_simple_resource_view.xml，将看到 Design 选项卡，它显示 activity_simple_resource_view.xml 在设备上的预览效果，以及 Text 选项卡，它显示布局文件的原始 XML。

![](img/931f28a06e14c31e8292242490ebd567_177_0.png)

图 6.4 使用 Android Studio 设计布局文件。

与大多数用户界面编辑器一样，Android Studio 能够很好地满足基本需求，让你轻松创建 TextView 和按钮等用户界面控件，并允许你在属性窗格中设置控件的属性。

现在是熟悉布局编辑器的好时机。尝试创建一个名为 parisView 的新 Android 项目（可作为示例项目使用）。导航到 res/layout/activity_paris_view.xml 布局文件并双击它以在编辑器中打开。默认情况下，它非常简单。

在 Design 预览的右侧，你会注意到 Component Tree 部分。此大纲是该布局文件的 XML 层次结构。默认情况下，你会看到一个 LinearLayout。如果你展开它，会看到它包含一个 TextView 控件。单击 textView 控件。你会发现 Android Studio 的 Properties 部分现在拥有该对象的所有可用属性。如果你向下滚动到名为 text 的属性，会发现它被设置为字符串资源变量 @string/hello_world。

> **提示** 你也可以通过在布局编辑器预览区域中单击特定控件来选择它们。当前选定的控件会被高亮显示。我们更倾向于使用 Component Tree，以确保我们单击的是预期的控件。

你可以使用布局编辑器来设置和预览布局控件属性。例如，你可以通过键入 `18pt`（一个尺寸）来修改 `TextView` 的 `textSize` 属性。你会在预览区域中立即看到对该属性更改的结果。

花点时间切换到 Text 视图。请注意，你设置的属性现在出现在 XML 中。如果你现在保存并在模拟器中运行项目，将看到与布局编辑器预览中类似的结果。

现在，在 Widgets 部分下的 Palette 中，将 `ImageView` 对象拖放到预览编辑器中。现在你的布局中有了一个新控件。将两个 PNG（或 JPG）图形文件拖入你的 `res/drawable` 项目目录，并将其命名为 `flag.png` 和 `background.png`。现在转到 Component Tree 以确保选中了 `ImageView`，然后浏览 `ImageView` 控件的属性，并通过键入 `@drawable/flag` 手动设置 `src` 属性。

顺便提一下，选择 `LinearLayout` 对象，并将其 `background` 属性设置为你添加的背景可绘制对象。

如果你保存布局文件并在模拟器（如图 6.5 所示）或手机上运行应用程序，将看到与布局编辑器 Design 视图中非常相似的结果。

![](img/931f28a06e14c31e8292242490ebd567_178_0.png)

图 6.5 在 Android 模拟器中显示带有 LinearLayout、TextView 和 ImageView 的布局。

## 以编程方式使用布局资源

布局中的对象，无论是 Button 还是 ImageView 控件，都派生自 View 类。以下是在 Activity 类中调用 setContentView() 之后检索名为 TextView01 的 TextView 对象的方法：

```
TextView txt = (TextView) findViewById(R.id.TextView01);
```

你还可以像访问任何 XML 文件一样访问布局资源的底层 XML。以下代码检索 main.xml 布局文件以进行 XML 解析：

```
XmlResourceParser myMainXml =
getResources().getLayout(R.layout.activity_paris_view);
```

开发者还可以定义具有独特属性的自定义布局。我们将在第 8 章“使用布局进行定位”中更多地讨论布局文件和设计 Android 用户界面。

## 警告

与你的项目关联的 Java 代码基本上不知道加载的是哪个版本的资源——是默认版本还是某个替代版本。提供替代布局资源时要格外小心。布局资源往往更加复杂；其中的子控件通常在代码中按名称引用。因此，如果你开始创建替代布局资源，请确保代码中引用的每个命名子控件在每个替代布局中都存在。例如，如果你有一个包含 Button 控件的用户界面，请确保 Button 控件的标识符（android:id）在横向、纵向和其他替代布局资源中是相同的。你可以在每个布局中包含不同的控件和属性，并随意重新排列它们，但那些以编程方式引用和交互的控件应在所有布局中都存在，以便无论加载哪个布局，你的代码都能平稳运行。如果不存在，你需要进行条件编码，或者甚至可能需要考虑屏幕是否差异大到应该由不同的 Activity 类来表示。

## 引用系统资源

除了项目中包含的资源之外，你还可以利用 Android SDK 提供的通用资源。你可以像访问自己的资源一样访问系统资源。Android 包包含各种资源，你可以通过查看 android.R 子类来浏览这些资源。在这里，你可以找到用于以下目的的系统资源：

- 用于淡入和淡出的动画序列
- 电子邮件/电话类型数组（家庭、工作等）
- 标准系统颜色
- 应用缩略图和图标的尺寸

