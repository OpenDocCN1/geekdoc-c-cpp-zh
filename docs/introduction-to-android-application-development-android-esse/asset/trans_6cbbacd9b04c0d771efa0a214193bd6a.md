

![](img/931f28a06e14c31e8292242490ebd567_275_0.png)

图 10.3 横向导航后进行返回导航的示意图（如图 10.1 所示）。

![](img/931f28a06e14c31e8292242490ebd567_275_1.png)

图 10.4 显示已启用向上导航。

执行后代导航后执行祖先导航（如图 10.2 所示）。

在应用中实现祖先导航，需要完成两件事。首先，确保你的后代 Activity 在应用清单中定义了正确的 parentActivityName 属性。然后，在 Activity 的 onCreate() 方法中，像下面这样简单调用 action bar 的 setDisplayHomeAsUpEnabled() 方法：

```
myActionBar.setDisplayHomeAsUpEnabled(true);
```

## 外部导航

外部导航是指用户从一个应用导航到另一个应用。有时这是为了使用 startActivityForResult() 从另一个应用检索结果，也可能是为了完全退出当前应用。

## 启动任务和导航返回栈

任务是一个或多个用于完成特定目标的 Activity。返回栈是 Android 按后进先出顺序管理这些 Activity 的地方。随着任务中 Activity 的创建，它们会按顺序添加到返回栈中。如果默认行为适用于某个 Activity，且用户按下返回按钮，Android 会移除栈中最后添加的 Activity。此外，如果用户改为按下主页按钮，则任务本身及其 Activity 会移至后台。用户稍后可以恢复该任务，因为将其移至后台不会销毁 Activity 或任务。

**提示**

你可以自定义返回栈中 Activity 的默认行为。要了解如何实现，应阅读以下 Android 文档：http://d.android.com/guide/components/tasks-and-back-stack.html#ManagingTasks。

## 使用 Fragment 进行导航

我们已详细介绍了使用 Activity 时各种导航场景的工作原理。至于 Fragment，可以说导航应如何处理取决于具体情况。

如果你使用 Fragment 实现了后代 ViewPager，且用户可能需要翻阅数十个甚至数百个 Fragment，那么仅为了让用户能够返回其祖先 Activity，就将每个 Fragment 都添加到返回栈中，可能不是个好主意。

如果是这样，且用户习惯使用返回按钮而非向上按钮，他或她可能会因为不得不翻阅数十个 Fragment 才能到达祖先 Activity 而感到极度沮丧。

很明显，应使用祖先导航来处理此场景，但并非每个用户都知道使用向上按钮。

当 Fragment 数量较少时，支持返回导航应该没问题。

在设计应用时，考虑一下如果你确实支持将每个 Fragment 都添加到返回栈中，用户会有什么体验。

毕竟，出于各种原因，你的应用可能需要支持该功能，但请务必意识到用户可能会如何体验你的应用。

## 屏幕之间的关系

图 10.6 显示了本章随附的 SimpleParentChildSibling 示例应用中屏幕之间层级关系的极其简单的屏幕映射。

要让应用理解各 Activity 之间的层级关系，你只需在 Android 清单文件的 <activity> 标签中添加 android:parentActivityName。为了确保在旧版 Android 上也能正常工作，还应定义一个名为 android.support.PARENT_ACTIVITY 的 <meta-data> 标签。完整的清单条目应如下所示：

```
<activity
    android:name=".FirstChildActivity"
    android:label="@string/title_activity_first_child"
    android:parentActivityName=".SimpleParentChildSiblingActivity" >
    <meta-data
        android:name="android.support.PARENT_ACTIVITY"
        android:value="com.introtoandroid.simpleparentchildsibling.
        SimpleParentChildSiblingActivity" />
</activity>
```

![](img/931f28a06e14c31e8292242490ebd567_277_0.png)

图 10.6 一个极其简单的屏幕映射显示了 SimpleParentChildSibling 代码示例中 Activity 的层级关系。

## Android 导航设计模式

Android 应用中常见许多设计模式。由于这些模式的有效性，Android 文档中重点介绍了其中许多模式。这里我们将介绍其中几种常见的导航设计模式。

## 目标

当你的应用需要完全替换当前屏幕且本章列出的其他模式均不适用时，请使用按钮等目标。图 10.7 显示了 SimpleParentChildSibling 应用启动器 Activity（左侧）带有三个目标导航按钮，以及 FirstChildActivity（右侧）带有两个同级目标导航按钮。

实现方法很简单：为 Button 绑定 OnClickListener()，使用应用上下文和要导航到的 Activity 创建一个 Intent，然后使用 startActivity() 方法启动该 Intent，如下所示：

```
Button firstChild = (Button) findViewById(R.id.firstChild);
firstChild.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View v) {
        Intent intent = new Intent(getApplicationContext(), FirstChildActivity.
                class);
        startActivity(intent);
    }
});
```

![](img/931f28a06e14c31e8292242490ebd567_279_0.png)

图 10.7 SimpleParentChildSibling 示例应用的截图显示了三个后代 Activity 导航按钮（左侧）、两个同级 Activity 导航按钮（右侧）以及 ActionBar 上的向上按钮（右侧）。

**提示**
本节提供的许多代码示例均摘自 SimpleViewPager、SimpleFabs、SimpleNavDrawer 和 SimpleMasterDetailFlow 应用。这些应用的源代码可在本书网站上下载。

### 滑动视图

当你需要翻阅潜在的大量信息（例如可能包含大量图片的图片库）时，请使用滑动视图。虽然这种实现方式与使用 ViewPager 的标签示例相似，但该模式不同之处在于它可能拥有无限数量的页面可供翻阅，而 TabLayout 通常拥有特定数量的标签可供翻阅。在图 10.8 中，左侧截图为第一张图片，右侧截图为第二张图片，中间截图显示了在两张图片之间滑动的情形。

这是一个名为 activity_simple_view_pager.xml 的布局文件，我们在其中向布局添加了 ViewPager：

```xml
<android.support.v4.view.ViewPager
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/pager"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

![](img/931f28a06e14c31e8292242490ebd567_280_0.png)

图 10.8 SimpleViewPager 应用使用 ViewPager 在两个视图之间滑动。

然后，在你的 AppCompatActivity 中，需要实现一个 FragmentPagerAdapter，用于跟踪滑动时正在翻阅的 Fragment 视图。这需要创建一个额外的布局资源，并在 Fragment 的 onCreateView() 方法中将该布局填充到 Fragment 中。以下是我们填充到 Fragment 中的 fragment_simple_view_pager.xml 文件：

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical"
    tools:context=".SimpleViewPagerActivity$PlaceholderFragment">

<ImageView
    android:id="@+id/image_view"
```

