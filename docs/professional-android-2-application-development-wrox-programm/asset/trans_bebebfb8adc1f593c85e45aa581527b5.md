

onResume 方法可以非常轻量。你不需要在这里重新加载 UI 状态，因为在需要时这由 onCreate 和 onRestoreInstanceState 方法处理。使用 onResume 重新注册你可能在 onPause 中暂停的任何 Broadcast Receivers 或其他进程。

## Android Activity 类

Android SDK 包含一系列 Activity 子类，用于封装常见用户界面小部件的使用。其中一些更有用的类列于此：

- **MapActivity** 封装在 Activity 中支持 MapView 小部件所需的资源处理。有关 MapActivity 和 MapView 的更多信息，请参见第 8 章。
- **ListActivity** 针对以绑定到数据源的 ListView 作为主要 UI 隐喻的 Activity 的包装器类，并公开列表项选择的事件处理程序。
- **ExpandableListActivity** 类似于 ListActivity，但支持 ExpandableListView
- **TabActivity** 使用选项卡小部件在它们之间切换，使你能够在单个屏幕中嵌入多个 Activity 或 View。

## 摘要

在本章中，你学习了如何使用松散耦合的应用程序组件（Activity、Service、内容提供程序、Intent 和由应用程序清单绑定在一起的广播接收器）来设计健壮的应用程序。

你了解了 Android 应用程序生命周期，了解每个应用程序的优先级由其进程状态决定，而进程状态又由其中组件的状态决定。

为了充分利用可用的广泛设备硬件和国际用户群，你学习了如何创建外部资源以及如何为特定位置、语言和硬件配置定义替代值。

接下来，你了解了 Application 类，以及如何扩展它以促进应用程序状态管理和组件间数据传输。

然后，你进一步了解了 Activity 及其在应用程序框架中的作用。除了学习如何创建新 Activity 之外，你还了解了 Activity 生命周期。特别是，你学习了 Activity 状态转换以及如何监控这些事件以确保无缝的用户体验。

最后，你了解了一些专门的 Android Activity 类。

在下一章中，你将学习如何创建用户界面。第 4 章将演示如何使用布局来设计 UI，然后介绍一些原生小部件，并向你展示如何扩展、修改和分组它们以创建专用控件。你还将学习如何从空白画布创建自己的独特用户界面元素，然后再了解 Android 菜单系统。

## 创建用户界面

### 本章内容？

- 使用 View 和布局
- 优化布局
- XML 可绘制资源
- 创建与分辨率无关的用户界面
- Android 菜单系统
- 扩展、分组、创建和使用 View

为你的应用程序创建引人入胜且直观的用户界面至关重要。确保它们既时尚易用又功能齐全，应是首要的设计优先事项。

引用 Stephen Fry 关于数字设备设计中风格作为实质一部分的重要性的话：

> 仿佛一个没有风格的设备还能正常工作。仿佛一个功能不出色的设备还能被称为时尚……是的，美很重要。哦，它很重要。它不是表面，不是附加品，它就是事物本身。
> — Stephen Fry, The Guardian（2007 年 10 月 27 日）

屏幕尺寸、显示分辨率和移动处理器性能的不断提升，使移动应用程序越来越注重视觉效果。虽然小巧的屏幕为创建复杂视觉界面的人带来了挑战，但移动设备的普及使这一挑战值得接受。

在本章中，你将了解基本的 Android UI 元素，并发现如何使用 View、ViewGroup 和布局为你的 Activity 创建功能性和直观的用户界面。

在了解 Android SDK 提供的一些控件后，你将学习如何扩展和自定义它们。使用 ViewGroup，你将看到如何组合 View 以创建由交互子控件组成的原子、可重用的 UI 元素。你还将学习如何创建自己的 View，以实现显示数据和与用户交互的创造性新方式。

Android 用户界面的各个元素通过各种派生自 ViewGroup 的布局管理器在屏幕上排列。正确使用布局对于创建良好的界面至关重要；本章介绍了几个原生布局类，并演示了如何使用它们以及如何创建自己的布局。

随着 Android 设备范围的迅速扩大，你的应用程序预期运行的屏幕尺寸和分辨率范围也随之增加。你将学习如何创建与分辨率无关的布局和可绘制对象，以及开发和测试 UI 的最佳实践，以便它们在所有目标屏幕上都显示效果出色。

Android 的应用程序和上下文菜单系统采用一种新方法，针对现代触摸屏设备进行了优化。作为对 Android UI 模型的考察的一部分，本章以探讨如何创建和使用 Activity 和上下文菜单而结束。

### 基本 Android UI 设计

用户界面 (UI) 设计、用户体验 (UX)、人机交互 (HCI) 和可用性都是庞大的主题，本书并未深入探讨。尽管如此，在创建用户界面时正确处理它们仍然很重要。

Android 为熟悉的编程隐喻引入了一些新术语，将在以下部分中详细探讨：

- View 是所有可视界面元素（通常称为控件或小部件）的基类。所有 UI 控件（包括布局类）都派生自 View。
- ViewGroup 是 View 类的扩展，可以包含多个子 View。扩展 ViewGroup 类以创建由互连子 View 组成的复合控件。ViewGroup 类还被扩展以提供布局管理器，帮助你在 Activity 中布局控件。
- Activity（如前一章详细所述）表示正在显示的窗口或屏幕。Activity 是 Android 中的窗体等效物。要显示用户界面，你将 View（通常是布局）分配给 Activity。

Android 提供了几种常见的 UI 控件、小部件和布局管理器。

对于大多数图形应用程序，你可能需要扩展和修改这些标准 View —— 或创建复合或全新的 View —— 以提供你自己的用户体验。

### 介绍 View

如前所述，Android 中的所有可视组件都派生自 View 类，并统称为 View。你经常会看到 View 被称为控件或小部件（不要与第 10 章中描述的主屏幕或应用小部件混淆）——如果你以前做过任何 GUI 开发，你可能对这些术语很熟悉。

ViewGroup 类是 View 的扩展，旨在包含多个 View。通常，ViewGroup 用于构建原子可重用组件或管理子 View 的布局。执行后者功能的 ViewGroup 通常称为布局。

由于所有可视元素都派生自 View，你可能会看到 widget 和 control 与 View 互换使用。

在创建第 2 章中的待办事项列表示例时，你已经了解了一个布局和两个原生 View —— LinearLayout、ListView 和 TextView。

在以下部分中，你将学习如何组合越来越复杂的 UI，从 SDK 中可用的 View 开始，然后学习如何扩展它们、构建自己的复合控件，并从头开始创建自己的自定义 View。

### 使用 View 创建 Activity 用户界面

新 Activity 以一个诱人的空白屏幕开始，你将在上面放置用户界面。要分配用户界面，请调用 setContentView，传入要显示的 View 实例或布局资源。由于空白屏幕并不特别鼓舞人心，你在重写 onCreate 处理程序时几乎总是会使用 setContentView 来分配 Activity 的用户界面。

setContentView 方法接受布局资源 ID（如第 3 章所述）或单个 View 实例。这使你可以在代码中或使用首选的外部布局资源技术来定义用户界面。

使用布局资源将表示层与应用程序逻辑解耦，提供了在不更改代码的情况下更改表示的灵活性。这使得可以指定针对不同硬件配置优化的不同布局，甚至可以根据硬件更改（例如屏幕方向）在运行时更改它们。

清单 4-1 演示了如何使用外部布局资源为 Activity 设置用户界面。你可以使用 findViewById 方法获取布局中使用的 View 的引用。此示例假设 main.xml 存在于项目的 res/layout 文件夹中。

```
LISTING 4-1: Inflating an Activity layout

@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    setContentView(R.layout.main);

    TextView myTextView = (TextView) findViewById(R.id.myTextView);
}
```

如果你更喜欢更传统的方法，可以在代码中构建用户界面。清单 4-2 演示了如何将新 TextView 分配为用户界面。

