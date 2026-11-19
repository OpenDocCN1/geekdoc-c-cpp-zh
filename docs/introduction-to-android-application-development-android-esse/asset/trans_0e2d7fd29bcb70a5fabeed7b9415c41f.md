

```
android:layout_width="match_parent"
android:layout_height="wrap_content" />
```

```
<TextView
    android:id="@+id/section_label"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:gravity="center_horizontal"
    android:paddingBottom="@dimen/activity_vertical_margin"
    android:paddingLeft="@dimen/activity_horizontal_margin"
    android:paddingRight="@dimen/activity_horizontal_margin"
    android:paddingTop="@dimen/activity_vertical_margin"
    android:textSize="16sp"
    android:textStyle="bold" />
</LinearLayout>
```

要了解 AppCompatActivity、Fragment 和 FragmentPagerAdapter 的实现方式，请参阅随章节下载提供的 SimpleViewPager 代码示例。

## 选项卡

当同一层级中有三个或更少相关内容区域时，使用固定选项卡或可滚动选项卡。建议使用 ViewPager 实现带有滑动功能的固定选项卡（参见图 10.9）。

实现选项卡与 ViewPager 示例类似，但我们必须在视图中添加 TabLayout。添加 TabLayout 的方法如下：

```
<android.support.design.widget.TabLayout
    android:id="@+id/tab_layout"
    android:layout_width="match_parent"
    android:layout_height="wrap_content" />
```

并且，在我们的 AppCompatActivity 中，必须向 TabLayout 添加 ViewPager.OnTabSelectedListener()。具体做法如下：

```
tabLayout.setOnTabSelectedListener(
    new TabLayout.OnTabSelectedListener(mViewPager));
```

要了解完整功能的实现方式，请参阅随章节下载提供的 SimpleTabs 代码示例。

![](img/931f28a06e14c31e8292242490ebd567_282_0.png)

图 10.9 SimpleTabs 应用程序实现了 TabLayout 和 ViewPager。

## 导航抽屉

当应用程序中有三个以上的顶级部分，并且除了顶级部分外还需要提供对较低级别部分的快速访问时，请使用导航抽屉。图 10.10 显示了一个使用导航抽屉的应用程序。有关使用导航抽屉的更多信息，请参阅 [Android 文档网站](http://d.android.com/training/implementing-navigation/nav-drawer.html)。

要添加导航抽屉，必须先在 build.gradle 应用模块文件中将 appcompat-v7 和 design 支持库添加为依赖项。添加后，依赖项如下所示：

```
dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile 'com.android.support:appcompat-v7:23.0.0'
    compile 'com.android.support:design:23.0.0'
}
```

![](img/931f28a06e14c31e8292242490ebd567_283_0.png)

图 10.10 SimpleNavDrawer 应用程序的截图显示导航抽屉处于打开状态。

然后只需按如下所示添加 DrawerLayout 和 NavigationView 小部件：

```
<android.support.v4.widget.DrawerLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:drawer="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/drawer_layout"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fitsSystemWindows="true"
    tools:context=".SimpleNavDrawerAndViewActivity">

<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical">

<TextView
    android:id="@+id/text_view"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:padding="16dp"
    android:text="@string/instructions"
    android:textSize="24sp"/>
</LinearLayout>

<android.support.design.widget.NavigationView
    android:id="@+id/nav_view"
    android:layout_width="wrap_content"
    android:layout_height="match_parent"
    android:layout_gravity="start"
    drawer:headerLayout="@layout/drawer_headers"
    drawer:menu="@menu/nav_drawer" />
</android.support.v4.widget.DrawerLayout>
```

最后，需要在 AppCompatActivity 中实现 NavigationView.OnNavigationItemSelectedListener()，以便您的应用程序能够处理导航选择。有关完整实现，请参阅 SimpleNavDrawer 应用程序。

## 主从详情流

当使用列表或网格等视图时，请使用带有 Fragment 的主从详情流，一个 Fragment 用于列表或网格，另一个 Fragment 用于关联的详情视图。在单窗格布局中选择 Fragment 列表或网格中的某个项目时，启动新 Activity 以显示 Fragment 详情视图。图 10.11 显示了在单窗格布局中运行的 SimpleMasterDetailFlow 应用程序；左侧显示主列表 Activity，右侧显示详情 Activity。在多窗格布局中，触摸列表或网格中的某个项目应在列表或网格旁边显示关联的详情 Fragment。图 10.12 显示了与图 10.11 中相同的主从详情流应用程序，只不过这次是在多窗格布局中，左侧为主列表 Fragment，右侧为详情 Fragment。该应用程序是使用 Android Studio 新建项目向导创建的，并选择了带有 Fragment 的空白 Activity 选项，并进行了小幅修改。这是在应用程序中实现基于 Fragment 设计的最快方法。

![](img/931f28a06e14c31e8292242490ebd567_285_0.png)

![](img/931f28a06e14c31e8292242490ebd567_285_1.png)

## 鼓励操作

在设计产品时，确定如何导航您的应用程序只是成功的一半。另一个挑战是想办法让用户执行应用程序中提供的操作。

操作与导航不同，因为它们通常旨在永久更改用户的数据。也就是说，Android 平台上针对向用户展示操作已经发展出了一些常见的设计模式。

### 菜单

向用户展示菜单以提示其采取特定操作的概念自 Android API Level 1 起就已存在。从 Android API Level 11 开始，菜单已被一种称为 ActionBar 的较新设计模式所取代，用于向用户展示操作。API Level 21 添加了 ActionBar 的一个通用版本，称为 Toolbar。对于 API Level 11 之前的应用程序，您可以考虑实现 Toolbar 的支持版本。我们将在下一节中详细介绍操作栏和工具栏。至于菜单，有三种不同类型的菜单可供使用：

- 选项菜单：选项菜单是您应该展示特定 Activity 可用操作的位置。在选项菜单中可展示的操作最多为六个。如果需要包含超过六个菜单项，将创建一个溢出菜单，您的操作将可从那里访问。最好将最常用的操作排在选项菜单的前面展示。
- 上下文菜单：您可以使用上下文菜单在用户长按发起选择事件时展示操作。如果您的 Activity 在选择事件时支持上下文菜单，则在选择某个项目后，将显示一个对话框，展示您的应用程序支持的各种操作。
- 弹出菜单：弹出菜单看起来像溢出式菜单项，用于显示与 Activity 中显示的内容相关的操作。

### 操作栏

如前一节所述，ActionBar 已成为向用户展示操作的首选方式。ActionBar 是放置您希望特定 Activity 提供的操作的位置。您可以在 Activity 或 Fragment 中向 ActionBar 添加操作或从中移除操作。

> **提示**
> 本节中提供的许多代码示例均摘自 SimpleActionMenu 应用程序。该应用程序的源代码可在本书网站上下载。

![](img/931f28a06e14c31e8292242490ebd567_287_0.png)

图 10.13 操作栏的各种表示形式。

您可以使用 ActionBar 显示各种元素，这些内容将在以下各节中详细介绍。图 10.13 显示了本章讨论的一些应用程序中 ActionBar 的四种不同状态。顶部的 ActionBar 是默认状态，仅显示应用程序名称。从上往下数第二个显示带有操作按钮和溢出图标的 ActionBar。从上往下数第三个显示打开的溢出菜单。底部显示启用了向上按钮的 ActionBar。

### 应用程序图标

您可以将应用程序的图标放置在 ActionBar 中。如果您的应用程序支持向上导航，则应用程序图标将放置在用户用于向上导航一级的位置附近。

### 视图控件

可以在 ActionBar 上放置一个 View 控件，以启用搜索或使用选项卡或下拉菜单进行导航等操作。

### 操作按钮

操作按钮通常是图标、文本或图标和文本的组合，用于显示您希望从 Activity 中向用户提供的操作。图 10.13 中从上往下数第二个 ActionBar 显示了两个操作，即添加按钮和关闭按钮，每个按钮都带有关联图标。

要向 ActionBar 添加操作按钮，必须向 Activity 添加菜单布局。以下是 SimpleActionMenu 应用程序中使用的菜单布局：

```
<menu xmlns:android="http://schemas.android.com/apk/res/android" >
    <item
        android:id="@+id/menu_add"
```

