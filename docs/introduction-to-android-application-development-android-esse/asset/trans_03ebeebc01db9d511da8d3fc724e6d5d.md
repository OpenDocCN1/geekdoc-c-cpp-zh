

```
(Continued)
text2.setText(R.string.string2);
text2.setTextSize(TypedValue.COMPLEX_UNIT_SP, 60);

int pixelDimen = (int) TypedValue.applyDimension(
        TypedValue.COMPLEX_UNIT_DIP, 16,
        getResources().getDisplayMetrics());

LinearLayout ll = new LinearLayout(this);
ll.setOrientation(LinearLayout.VERTICAL);
ll.setPadding(pixelDimen, pixelDimen,
        pixelDimen, pixelDimen);
ll.addView(text1);
ll.addView(text2);

setContentView(ll);
}
```

当 Activity 创建时会调用 onCreate() 方法。此方法首先通过调用超类的 onCreate() 方法进行一些常规的清理工作。

接下来，配置 ActionBar 并实例化两个 TextView 控件。使用 setText() 方法设置每个 TextView 的 Text 属性。所有 TextView 属性（例如 TextSize）都通过对 TextView 控件进行方法调用来设置。这些操作的功能与在 Android Studio 布局编辑器中设置 Text 和 TextSize 属性相同，只不过这些属性是在运行时设置，而不是在编译到应用包中的布局文件中定义的。

> XML 属性名称通常与以编程方式获取和设置同一控件属性的方法调用相似。例如，android:visibility 映射到 setVisibility() 和 getVisibility() 方法。在前面的示例 TextView 中，获取和设置 TextSize 属性的方法分别是 getTextSize() 和 setTextSize()。

为适当显示 TextView 控件，我们需要将它们封装在某种容器（布局）中。在此示例中，我们使用将方向设置为 VERTICAL 的 LinearLayout，以便第二个 TextView 位于第一个 TextView 下方，且各自左对齐屏幕。我们将两个 TextView 控件按希望显示的顺序添加到 LinearLayout 中。

最后，我们调用 Activity 类的一部分 setContentView() 方法，在屏幕上绘制 LinearLayout 及其内容。

由此可见，随着添加更多 View 控件以及每个 View 需要更多属性，代码量会迅速增长。以下是相同布局的 XML 布局文件形式：

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <TextView
        android:id="@+id/textView1"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="@string/string1" />
    <TextView
        android:id="@+id/textView2"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:textSize="60sp"
        android:text="@string/string2" />
</LinearLayout>
```

您可能会注意到，这并非前一节代码示例的字面翻译，尽管输出结果相同，如图 8.1 所示。

首先，在 XML 布局文件中，layout_width 和 layout_height 是必需属性。接下来，您会发现每个 TextView 控件都分配了一个唯一的 id 属性，以便在运行时可以以编程方式访问。最后，textSize 属性需要定义其单位。XML 属性采用尺寸类型。

最终结果与以编程方式的方法仅略有不同。然而，它更易于阅读和维护。现在您只需一行代码即可显示此布局视图。同样，布局资源存储在 res/layout/resource_based_layout.xml 文件中：

```
setContentView(R.layout.resource_based_layout);
```

![](img/931f28a06e14c31e8292242490ebd567_219_0.png)

图 8.1 创建屏幕的两种不同方法在此显示的结果完全相同。

## 组织您的用户界面

在第 7 章“探索构建块”中，我们讨论了 View 类是 Android 中用户界面的构建块。所有用户界面控件（例如 Button、Spinner 和 EditText）都派生自 View 类。

现在我们考虑一种称为 ViewGroup 的特殊 View。派生自 ViewGroup 的类使开发者能够以有组织的方式在屏幕上显示 TextView 和按钮等 View 控件。

理解 View 和 ViewGroup 之间的区别非常重要。与其他 View 控件（包括上一章中的控件）一样，ViewGroup 控件代表一块屏幕空间矩形。使 ViewGroup 与典型控件不同的是，ViewGroup 对象包含其他 View 控件。包含其他 View 控件的 View 称为父视图。父视图包含称为子视图或子项的 View 控件。

您可以使用 addView() 方法以编程方式将子 View 控件添加到 ViewGroup。在 XML 中，您可以通过在 XML 中将子 View 控件定义为子节点（在父 XML 元素内，如我们多次使用 LinearLayout ViewGroup 所见）来向 ViewGroup 添加子对象。

ViewGroup 子类分为两类：

- 布局类
- 视图容器控件

### 使用 ViewGroup 子类进行布局设计

用于屏幕设计的许多最重要的 ViewGroup 子类都以“Layout”结尾。例如，最常见的布局类有 LinearLayout、RelativeLayout、TableLayout、FrameLayout 和 GridLayout。您可以使用每个类以不同的方式在屏幕上定位其他 View 控件。例如，我们一直在使用 LinearLayout 在屏幕上以单列垂直排列各种 TextView 和 EditText 控件。用户通常不会直接与布局交互。相反，他们与布局包含的 View 控件进行交互。

### 使用 ViewGroup 子类作为视图容器

ViewGroup 子类的第二类是间接的“子类”——有些是正式的，有些是非正式的。这些特殊的 View 控件像 Layout 对象一样充当 View 容器，但它们还提供某种主动功能，使用户能够像与其他控件一样与它们交互。不幸的是，这些类没有任何便捷的名称；相反，它们根据所提供的功能类型命名。

属于此类别的类包括 RecyclerView、GridView、ImageSwitcher、ScrollView 和 ListView。将这些对象视为不同类型的 View 浏览器或容器类可能会有所帮助。ListView 和 RecyclerView 将每个 View 控件显示为列表项，用户可以使用垂直滚动功能浏览各个控件。

### 使用内置布局类

我们已经多次讨论过 LinearLayout 布局，但还有几种其他类型的布局。每种布局都有不同的用途，并在屏幕上以不同的顺序显示其子 View 控件。布局派生自 android.view.ViewGroup。

Android SDK 框架内置的布局类型包括以下几种：

- LinearLayout
- RelativeLayout
- FrameLayout
- TableLayout
- GridLayout

> **提示**
> 本节提供的许多代码示例均摘自 SimpleLayout 应用程序。SimpleLayout 应用程序的源代码可在本书网站上下载。

无论类型如何，所有布局都有基本布局属性。布局属性适用于该布局中的任何子 View 控件。您可以在运行时以编程方式设置布局属性，但理想情况下，您应在 XML 布局文件中使用以下语法设置它们：android:layout_attribute_name="value"

所有 ViewGroup 对象共享多个布局属性。这些属性包括尺寸属性和边距属性。基本布局属性可在 ViewGroup.LayoutParams 类中找到。边距属性使布局中的每个子 View 在每个边上都能具有边距填充。这些属性可在 ViewGroup.MarginLayoutParams 类中找到。还有许多 ViewGroup 属性用于处理子 View 的绘制边界和动画设置。

所有 ViewGroup 子类型共享的一些重要属性如表 8.1 所示。

以下是一个 XML 布局资源示例，其中 LinearLayout 设置为屏幕大小，方向为垂直，以便所有子元素以线性方式垂直显示，并包含一个设置为 LinearLayout（因此也是屏幕）完整高度和宽度的 TextView：

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">
    <TextView
        android:id="@+id/TextView01"
        android:layout_height="match_parent"
        android:layout_width="match_parent" />
</LinearLayout>
```

以下是一个在布局资源文件中通过 XML 设置了一些边距的 Button 对象示例：

```xml
<Button
    android:id="@+id/Button01"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    style="@android:button"
    android:text="Press Me"
    android:layout_marginRight="20dp"
    android:layout_marginTop="60dp" />
```

