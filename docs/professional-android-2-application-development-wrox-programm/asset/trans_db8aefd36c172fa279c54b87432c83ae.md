

- #RGB
- #RRGGBB
- #ARGB
- #AARRGGBB

以下示例展示了如何指定完全不透明的蓝色和半透明的绿色。

```xml
<color name="opaque_blue">#00F</color>
<color name="translucent_green">#7700FF00</color>
```

## 尺寸

尺寸最常在样式和布局资源中引用。它们对于创建布局常量（如边框和字体高度）很有用。

要指定尺寸资源，请使用 `<dimen>` 标签，指定尺寸值，后跟描述您的尺寸比例的标识符：

- px（屏幕像素）
- in（物理英寸）
- pt（物理磅）
- mm（物理毫米）
- dp（相对于 160-dpi 屏幕的密度无关像素）
- sp（缩放无关像素）

这些选项让您不仅可以以绝对值定义尺寸，还可以使用考虑不同屏幕分辨率和密度的相对比例，以简化不同硬件上的缩放。

以下 XML 片段展示了如何为大字体大小和标准边框指定尺寸值：

```xml
<dimen name="standard_border">5dp</dimen>
<dimen name="large_font_size">16sp</dimen>
```

## 样式和主题

样式资源可让您的应用程序保持一致的外观和手感，使您能够指定 View 使用的属性值。主题和样式最常见的用途是存储应用程序的颜色和字体。

您可以通过在项目清单中简单地指定不同的样式作为主题，轻松更改应用程序的外观。

要创建样式，请使用包含 `name` 属性并包含一个或多个 `item` 标签的 `<style>` 标签。每个 `item` 标签应包含一个 `name` 属性，用于指定正在定义的属性（如字体大小或颜色）。标签本身应包含值，如以下骨架代码所示。

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
	<style name="StyleName">
		<item name="attributeName">value</item>
	</style>
</resources>
```

样式支持使用 `<style>` 标签上的 parent 属性进行继承，从而轻松创建简单的变体。

以下示例展示了两个也可用作主题的样式：一个设置多个文本属性的基础样式，以及一个修改第一个样式以指定较小字体的第二个样式。

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="BaseText">
        <item name="android:textSize">14sp</item>
        <item name="android:textColor">#111</item>
    </style>
    <style name="SmallText" parent="BaseText">
        <item name="android:textSize">8sp</item>
    </style>
</resources>
```

## 可绘制对象

可绘制对象资源包括位图和 NinePatch（可拉伸 PNG）图像。它们还包括可在 XML 中定义的复杂组合可绘制对象，例如 LevelListDrawables 和 StateListDrawables。

NinePatch 可绘制对象和复杂组合资源将在下一章中更详细地介绍。

所有可绘制对象都作为单独的文件存储在 `res/drawable` 文件夹中。可绘制对象资源的资源标识符是不带扩展名的小写文件名。

> 位图资源的首选格式是 PNG，但也支持 JPG 和 GIF 文件。

## 布局

布局资源可让您通过在 XML 而非代码中设计用户界面布局来解耦表示层。

布局最常见的用途是为 Activity 定义用户界面。在 XML 中定义后，布局会使用 `setContentView()` 在 Activity 中“加载”，通常在 `onCreate` 方法中。您可以从其他布局资源中引用布局，例如 List View 中每行的布局。有关在 Activity 中使用和创建布局的更多详细信息，请参见第 4 章。

在 Android 中，使用布局创建屏幕是最佳实践 UI 设计。将布局与代码解耦，可让您为不同的硬件配置创建优化的布局，例如不同的屏幕尺寸、方向，或键盘和触摸屏的存在。

每个布局定义都存储在 res/layout 文件夹中的单独文件中，每个文件包含一个布局。文件名随后成为资源标识符。

下一章将详细介绍布局容器和 View 元素，但作为示例，清单 3-2 显示了新建项目向导创建的布局。它使用线性布局（在第 4 章中有更详细的描述）作为布局容器，用于显示“Hello World”问候语的文本视图。

**清单 3-2：Hello World 布局**

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent">
    <TextView
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:text="Hello World!" />
</LinearLayout>
```

## 动画

Android 支持两种类型的动画。补间动画可用于旋转、移动、拉伸和淡化 View；或者您可以创建逐帧动画来显示一系列可绘制对象图像。有关创建、使用和应用动画的全面概述，请参见第 15 章。

将动画定义为外部资源可让您在多个位置重复使用同一序列，并根据设备硬件或方向呈现不同动画的机会。

### 补间动画

每个补间动画都存储在项目 res/anim 文件夹中的单独 XML 文件中。与布局和可绘制对象资源一样，动画的文件名用作其资源标识符。

动画可以定义为 alpha（淡入淡出）、scale（缩放）、translate（移动）或 rotate（旋转）的变化。

表 3-1 显示了每种动画类型支持的有效属性和属性值。

您可以使用 set 标签创建动画组合。动画集包含一个或多个动画转换，并支持各种其他标签和属性，以自定义集中每个动画的运行时间和方式。

以下列表显示了可用的一些 set 标签。

- duration 动画持续时间（以毫秒为单位）。
- startOffset 动画开始前的毫秒延迟。
- fillBefore true 表示在动画开始前应用动画转换。
- fillAfter true 表示在动画结束后应用动画转换。
- interpolator 设置此效果的速度随时间如何变化。第 15 章探讨了可用的插值器。要指定一个，请引用系统动画资源 android:anim/interpolatorName。

### 表 3-1：动画类型属性

| 动画类型 | 属性 | 有效值 |
| :--- | :--- | :--- |
| Alpha | fromAlpha/toAlpha | 0 到 1 之间的浮点数 |
| Scale | fromXScale/toXScale | 0 到 1 之间的浮点数 |
| | fromYScale/toYScale | 0 到 1 之间的浮点数 |
| Translate | fromX/toX | 0 到 1 之间的浮点数 |
| | fromY/toY | 0 到 1 之间的浮点数 |
| Rotate | fromDegrees/toDegrees | 0 到 360 之间的浮点数 |
| | pivotX/pivotY | 图形宽度/高度的百分比字符串，范围从 0% 到 100% |

> 如果不使用 startOffset 标签，集中的所有动画效果将同时执行。

以下示例展示了一个动画集，它在目标缩小并淡出的同时使其旋转 360 度。

```xml
<?xml version="1.0" encoding="utf-8"?>
<set xmlns:android="http://schemas.android.com/apk/res/android"
    android:interpolator="@android:anim/accelerate_interpolator">
    <rotate
        android:fromDegrees="0"
        android:toDegrees="360"
        android:pivotX="50%"
        android:pivotY="50%"
        android:startOffset="500"
        android:duration="1000" />
    <scale
        android:fromXScale="1.0"
        android:toXScale="0.0"
```

