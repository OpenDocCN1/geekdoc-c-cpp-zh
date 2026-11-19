

![](img/931f28a06e14c31e8292242490ebd567_249_0.png)

图 9.1 不使用 Fragment 的传统屏幕工作流。

带有 ListView 控件的 ListActivity。ListView 中的每个项目都代表来自期刊的、你可能想阅读的文章。当你点击特定文章时，由于这是一个在线新闻期刊应用程序，你会被导航到一个新屏幕，该屏幕在 WebView 控件中显示文章内容。这种传统的屏幕工作流如图 9.1 所示。

这种工作流在小屏幕智能手机上运行良好，但在平板电脑或电视上会浪费所有空间。在这里，你可能希望能够在同一屏幕上浏览文章列表并预览或阅读文章。如果我们将 ListView 和 WebView 的屏幕功能组织成两个独立的 Fragment 组件，当屏幕空间允许时，我们可以轻松创建一个在同一屏幕上同时包含两者的布局，如图 9.2 所示。

## 了解 Fragment 生命周期

我们在第四章“了解应用程序组件”中讨论了 Activity 生命周期。现在让我们看看 Fragment 如何融入其中。首先，Fragment 必须托管在 Activity 类中。它有自己的生命周期，但不是可以在 Activity 上下文之外独立存在的独立组件。

当整个用户界面状态被移至单独的 Fragment 时，Activity 类管理的责任大大简化了。布局中仅包含 Fragment 的 Activity 类不再需要花费大量时间保存和恢复其状态，因为 Activity 对象现在会自动跟踪当前附加的任何 Fragment。Fragment 组件本身使用自己的生命周期跟踪其自身状态。当然，你可以直接在 Activity 类中将 Fragment 与 View 控件混合使用。Activity 类将像往常一样负责管理 View 控件。

Activity 必须专注于管理其 Fragment 类。Activity 与其 Fragment 组件之间的协调由 FragmentManager（android.app.FragmentManager）促进。FragmentManager 从 Activity 和 Fragment 类中均可用的 getFragmentManager() 方法获取。当使用支持库时，协调由 FragmentManager（android.support.v4.app.FragmentManager）促进，并从 FragmentActivity 支持 API 的 getSupportFragmentManager() 方法获取。

## 定义 Fragment

在应用程序中定义为常规类的 Fragment 实现可以通过使用 <fragment> XML 标签添加到布局资源文件中，然后使用标准 setContentView() 方法加载到 Activity 中，该方法通常在 Activity 的 onCreate() 方法中调用。

当你在 XML 布局文件中引用在应用程序包中定义的 Fragment 类时，请使用 <fragment> 标签。此标签有几个重要属性。

具体来说，你需要将 Fragment 的 android:name 属性设置为完全限定的 Fragment 类名。你还需要使用 android:id 属性为项目提供唯一标识符，以便在需要时可以以编程方式访问该组件。你仍然需要为布局中的任何其他控件一样设置组件的 layout_width 和 layout_height 属性。下面是一个引用名为 VeggieGardenListFragment 的类的 <fragment> 布局引用的简单示例，该类定义为包中的 .java 类：

```
<fragment
    android:name="com.introtoandroid.simplefragments.VeggieGardenListFragment"
    android:id="@+id/list"
    android:layout_width="match_parent"
    android:layout_height="match_parent" />
```

### 管理 Fragment 修改

如你所见，当在单个 Activity 中的单个屏幕上有多个 Fragment 组件时，一个 Fragment（例如我们的新闻 ListView Fragment）上的用户交互通常会导致 Activity 更新另一个 Fragment（例如我们的文章 WebView Fragment）。对 Fragment 的更新或修改使用 FragmentTransaction（android.app.FragmentTransaction 或 android.support.v4.app.FragmentTransaction）来执行。可以使用 FragmentTransaction 操作对 Fragment 应用许多不同的操作，例如以下操作：

- Fragment 可以附加或重新附加到父 Activity。
- Fragment 可以从视图中隐藏和取消隐藏。

也许此时你在想，返回按钮如何适应基于 Fragment 的用户界面设计。嗯，现在父 Activity 类有自己的返回栈。作为开发人员，你可以通过使用 FragmentTransaction 对象的 addToBackStack() 方法来决定哪些 FragmentTransaction 操作值得存储在返回栈中，哪些不值得。例如，在我们的新闻应用程序示例中，我们可能希望在 WebView Fragment 中显示的每篇文章都添加到父 Activity 类的返回栈中，以便当用户点击返回按钮时，他或她可以浏览已读文章，然后才完全退出 Activity。

### 使用 Activity 附加和分离 Fragment

在你拥有想要包含在 Activity 类中的 Fragment 后，Fragment 的生命周期就会发挥作用。以下回调方法对于管理 Fragment 的生命周期很重要，因为它在创建并在不再使用时被销毁。其中许多生命周期事件与 Activity 生命周期中的事件相似：

- 当 Fragment 首次附加到特定 Activity 类时，会调用 onAttach() 回调方法。
- 当 Fragment 首次被创建时，会调用 onCreate() 回调方法。
- 当与 Fragment 关联的用户界面布局或 View 层次结构应该被创建时，会调用 onCreateView() 回调方法。
- onActivityCreated() 回调方法会在父 Activity 类的 onCreate() 方法完成时通知 Fragment。
- 当 Fragment 的用户界面变得可见但尚未活跃时，会调用 onStart() 回调方法。
- onResume() 回调方法在 Activity 恢复后或 Fragment 使用 FragmentTransaction 更新后，使 Fragment 的用户界面处于可交互的活跃状态。
- 当父 Activity 暂停，或 Fragment 正在被 FragmentTransaction 更新时，会调用 onPause() 回调方法。它表示 Fragment 不再活跃或不在前台。
- 当父 Activity 停止，或 Fragment 正在被 FragmentTransaction 更新时，会调用 onStop() 回调方法。它表示 Fragment 不再可见。
- onDestroyView() 回调方法用于清理与 Fragment 关联的任何用户界面布局或 View 层次结构资源。
- onDestroy() 回调方法用于清理与 Fragment 关联的任何其他资源。
- onDetach() 回调方法在 Fragment 即将从 Activity 类分离之前调用。

## 使用特殊类型的 Fragment

回顾第八章“使用布局定位”，有一些特殊的 Activity 类用于管理某些常见类型的用户界面。例如，ListActivity 类简化了管理 ListView 控件的 Activity 的创建。同样，PreferenceActivity 类简化了管理共享偏好设置的 Activity 的创建。正如我们在新闻阅读器应用程序示例中看到的，我们通常希望在 Fragment 组件中使用 ListView 和 WebView 等用户界面控件。

由于 Fragment 的设计目的是将此功能从 Activity 类中解耦，你现在会发现执行此功能的等效 Fragment 子类。你希望熟悉的一些专业 Fragment 类包括以下内容：

- ListFragment（android.app.ListFragment）：类似于 ListActivity，此 Fragment 类托管 ListView 控件。
- PreferenceFragment（android.preference.PreferenceFragment）：类似于 PreferenceActivity，此 Fragment 类让你轻松管理用户偏好设置。

