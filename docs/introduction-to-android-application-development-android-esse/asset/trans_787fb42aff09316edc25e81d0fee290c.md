

![](img/931f28a06e14c31e8292242490ebd567_306_0.png)

图 11.1 仅应用默认主题并进行基本定位的 StylesAndThemes 应用程序；左侧截图显示浅色主题，右侧截图显示深色主题。

您会在可绘制对象位置插入图标或图像。以下是在 res/drawable/circle.xml 文件中定义的形状可绘制对象：

```xml
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="oval">
    <solid
        android:color="@color/circle" />
    <size
        android:width="40dp"
        android:height="40dp"/>
</shape>
```

## 主题和样式继承

就像 Java 类可以从其他类继承功能一样，主题和样式也是如此。这意味着您可以将属性应用于主题或样式，并从您定义的主题或样式继承新主题或样式；您还可以覆盖任何现有属性或定义新属性。

StylesAndThemes 应用程序的所有主题都将继承我们之前应用的 Brand 或 Toolbar 主题。将有两个主题，一个是 Green，一个是 Orange，但本章的大部分内容将侧重于 Green 主题。要创建继承自 Brand 的应用程序品牌 Green 主题，请将以下内容添加到 themes.xml 文件中：

```xml
<style name="Brand.Green" parent="Brand">
    <!-- Define your green brand theme here -->
</style>
```

要创建继承自默认 Toolbar 主题的 Toolbar Green 主题，请将以下内容添加到 themes.xml 文件中：

```xml
<style name="Toolbar.Green" parent="Toolbar">
    <!-- Define your green toolbar theme here -->
</style>
```

上述 Brand.Green 和 Toolbar.Green 主题都将包含所有应用程序主题属性。

## 颜色

应用程序的颜色定义在 res/values/colors.xml 文件中。我们在第 6 章“管理应用程序资源”中讨论过颜色资源。要定义颜色，只需像下面这样在 colors.xml 文件的颜色标签中添加 RGB 值即可：

```xml
<color name="black">#000000</color>
```

这会将 #000000（设置黑色的 RGB 值）添加到名为 black 的颜色资源中。您也可以像下面这样引用以这种方式指定的颜色资源：

```xml
<color name="circle">@color/black</color>
```

这会引用您使用 @color/black 值定义的黑色，并将该颜色应用到 circle 颜色资源。这对于创建颜色主列表并引用该特定颜色（而不是在整个应用程序中使用 RGB 值）非常有用，因此如果您需要更改颜色，只需在一个位置更改颜色即可。

此外，Android Studio 很有帮助，因为它会显示 XML 元素的颜色。图 11.2 显示了 colors.xml 文件中定义的颜色，在最左侧列中，可以看到特定元素的实际颜色。

图 11.3 显示应用于特定样式属性的颜色，同样，您会看到 Android Studio 在最左侧列中显示应用于属性的颜色。

```xml
<color name="theme_green_primary" ...>
<color name="theme_green_primary_dark" ...>
<color name="theme_green_primary_light" ...>
<color name="theme_green_accent" ...>
<color name="theme_green_background" ...>
<color name="theme_green_divider" ...>
<color name="theme_green_text_primary" ...>
<color name="theme_green_text_secondary" ...>
<color name="theme_green_text_primary_inverse" ...>
<color name="theme_green_text_secondary_inverse" ...>
<color name="theme_green_icon" ...>
<color name="theme_green_icon_inverse" ...>
<color name="theme_green_ripple" ...>
<color name="theme_green_window_background" ...>
```

图 11.2 Android Studio 在最右侧列中显示颜色资源的颜色。

```xml
<style name="Base" parent="Theme.AppCompat.Light">
    <item name="colorPrimary">@color/theme_green_primary</item>
    ...
</style>
```

图 11.3 Android Studio 在最右侧列中显示样式属性的颜色。

在为应用程序进行颜色品牌化时，您应该了解一些主题属性。当您为样式颜色属性之外的系统属性选择了颜色调色板时，这些属性非常有用：

- colorPrimary: 为 ActionBar 上色。
- colorAccent: 为 View 控件的强调色上色。
- colorPrimaryDark: 为状态栏上色。
- colorControlHighlight: 为 View 被触摸时出现的高亮上色。
- statusBarColor: 为状态栏上色，但此属性仅适用于 API 级别 21+。
- navigationBarColor: 为导航栏上色；在带有硬件导航栏的设备上可能无法定义，且仅适用于 API 级别 21+ 的设备。
- android:windowBackground: 为应用程序的根背景区域上色。

## 布局

与其讨论图 11.1 中布局的创建细节，不如参考 StylesAndThemes 应用程序的布局文件。activity_styles_and_themes.xml 和 toolbar.xml 文件显示了应用了基本定位但未应用样式的默认布局。请使用此文件作为指南，了解此布局的创建方式，并将其与（例如）Green 主题进行比较。等效布局是 activity_green_brand.xml 和 green_toolbar.xml 文件。我们将不深入探讨布局的所有细节，而是讨论布局最显著的特性。

## 合并和包含

您可能已经注意到 toolbar.xml 文件。该文件的根 XML 标记为 <merge>，其中定义了一个子 Toolbar 小部件。<merge> 标记允许您为应用程序创建可重用组件。与其在布局中多次定义相同的组件，不如在其自身文件中以 <merge> 作为根标记定义一次，然后使用 <include> 标记将该布局包含到另一个布局中。您也可以使用 LinearLayout 或 RelativeLayout 等作为 Toolbar 的根，然后将该布局包含到另一个布局中，但 <merge> 标记不会增加额外的资源消耗，而 LinearLayout 或 RelativeLayout 会。

### 应用合并

这里，我们展示了 <merge> 标记内包含 Toolbar 小部件的 toolbar.xml 文件：

```xml
<?xml version="1.0" encoding="utf-8"?>
<merge>
<android.support.v7.widget.Toolbar
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/toolbar"
    android:layout_width="match_parent"
    android:layout_height="?attr/actionBarSize"
    android:layout_alignParentTop="true"
    android:background="@color/default_toolbar"
    android:elevation="@dimen/highElevation"
    android:minHeight="?attr/actionBarSize"
    tools:showIn="@layout/activity_styles_and_themes" />
</merge>
```

### 应用包含

这里，我们展示了 toolbar.xml 被包含在 activity_styles_and_themes.xml 文件中，使用引用 toolbar 布局的 include 语句：

```xml
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/relative_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    tools:context=".DefaultBrandActivity">

    <include layout="@layout/toolbar" />

</RelativeLayout>
```

## TextInputLayout

设计支持库中添加的一个新小部件是 TextInputLayout。此小部件包装一个 EditText，并允许 EditText 的 android:hint 属性浮动在 EditText 上方以便持续查看，而不是在用户开始向 EditText 字段输入文本后提示消失。以下是在 StylesAndThemes 应用程序中可以找到的 TextInputLayout 实现：

```xml
<android.support.design.widget.TextInputLayout
    android:id="@+id/input_layout02"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_centerVertical="true"
    android:layout_toEndOf="@id/circle05">

    <EditText
        android:id="@+id/editText02"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:hint="@string/hint"
        android:text="@string/editText" />

</android.support.design.widget.TextInputLayout>
```

## FloatingActionButton

FloatingActionButton 在第 10 章“使用模式进行架构设计”中作为一种模式引入。在这里，您可以看到定义的 FloatingActionButton，并注意 android:elevation 属性的值为 @dimen/highElevation，这是在 res/values/dimens.xml 文件中定义的 6dp 尺寸：

```xml
<android.support.design.widget.FloatingActionButton
    android:id="@+id/fab"
```

