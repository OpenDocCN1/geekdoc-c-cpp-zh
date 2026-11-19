

| 属性名称（均以 android: 开头） | 适用对象 | 描述 | 值 |
| :--- | :--- | :--- | :--- |
| layout_height | 父视图、子视图 | 视图的高度。用于布局中子视图控件的属性。某些布局中为必需，其他布局中为可选。 | 尺寸值或 match_parent 或 wrap_content。 |
| layout_width | 父视图、子视图 | 视图的宽度。用于布局中子视图控件的属性。某些布局中为必需，其他布局中为可选。 | 尺寸值或 match_parent 或 wrap_content。 |
| layout_margin | 父视图、子视图 | 视图四周的额外空间。 | 尺寸值。如有必要，请使用更具体的边距属性来控制各个边距侧面。 |

请记住，布局元素可以覆盖屏幕上的任何矩形空间；它不需要填充整个屏幕。布局可以相互嵌套。当开发者需要组织屏幕元素时，这提供了极大的灵活性。通常，先以 RelativeLayout、FrameLayout 或 LinearLayout 作为整个屏幕的父布局，然后在父布局内使用最合适的布局类型来组织各个屏幕元素。

现在让我们逐个讨论每种常见布局类型以及它们之间的区别。

## 使用 LinearLayout

LinearLayout 视图将其子视图控件组织在单行中，如图 8.2 所示，或单列中，具体取决于其 orientation 属性是设置为 horizontal 还是 vertical。这是创建表单的一种非常实用的布局方法。

可以在 android.widget.LinearLayout.LayoutParams 中找到适用于 LinearLayout 子视图控件的布局属性。表 8.2 描述了特定于 LinearLayout 视图的一些重要属性。

> 注意
> 要了解有关 LinearLayout 的更多信息，请参阅 Android API 指南中关于 http://d.android.com/guide/topics/ui/layout/linear.html 的讨论。

![](img/931f28a06e14c31e8292242490ebd567_223_0.png)

图 8.2 LinearLayout 示例（水平方向）。

### 表 8.2 重要的 LinearLayout 视图属性

| 属性名称（均以 android: 开头） | 适用对象 | 描述 | 值 |
| :--- | :--- | :--- | :--- |
| orientation | 父视图 | 布局是控件的单行（水平）或单列（垂直）。 | horizontal 或 vertical。 |
| gravity | 父视图 | 布局中子视图的重力。 | 一个或多个由 '|' 分隔的常量。可用常量包括 top、bottom、left、right、center_vertical、fill_vertical、center_horizontal、fill_horizontal、center、fill、clip_vertical、clip_horizontal、start 和 end。 |
| weightSum | 父视图 | 所有子控件权重的总和。 | 定义所有子控件权重总和的数字。默认值为 1。 |
| layout_gravity | 子视图 | 特定子视图的重力。用于定位视图。 | 一个或多个由 "|" 分隔的常量。可用常量包括 top、bottom、left、right、center_vertical、fill_vertical、center_horizontal、fill_horizontal、center_vertical、fill_vertical、clip_horizontal、start 和 end。 |
| layout_weight | 子视图 | 特定子视图的权重。用于提供在父控件中使用的屏幕空间比例。 | 父视图中所有子视图的值之和必须等于父 LinearLayout 控件的 weightSum 属性。例如，一个子控件的值可能为 .3，另一个为 .7。 |

**注意**

v7 appcompat 库提供了一个 LinearLayoutCompat 类，该类提供了较新 API 版本中具有向后兼容性的 LinearLayout 功能，使这些功能一直可用到 API 级别 7。您可以在此处了解有关该类的更多信息：http://d.android.com/reference/android/support/v7/widget/LinearLayoutCompat.html。

## 使用 RelativeLayout

RelativeLayout 视图使您可以指定子视图控件之间的相对位置。例如，您可以将子视图设置为位于另一个视图（通过其唯一标识符引用）的“上方”、“下方”、“左侧”或“右侧”。您还可以将子控件相互对齐或相对于父布局边缘对齐。组合使用 RelativeLayout 属性可以简化有趣用户界面的创建，而无需使用多个布局组来实现所需效果。图 8.3 显示了 Button 控件之间的相对位置。

![](img/931f28a06e14c31e8292242490ebd567_225_0.png)

图 8.3 RelativeLayout 用法示例。

可以在 android.widget.RelativeLayout.LayoutParams 中找到适用于 RelativeLayout 子视图控件的布局属性。表 8.3 描述了特定于 RelativeLayout 视图的一些重要属性。

以下是一个带有 RelativeLayout 和两个子视图控件的 XML 布局资源示例——一个相对于其父项对齐的 Button 对象，以及一个相对于 Button（和父项）对齐和定位的 ImageView：

```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android=
    "http://schemas.android.com/apk/res/android"
    android:id="@+id/RelativeLayout01"
    android:layout_height="match_parent"
    android:layout_width="match_parent">
<Button
    android:id="@+id/ButtonCenter"
    android:text="Center"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_centerInParent="true" />
<ImageView
android:id="@+id/ImageView01"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:layout_above="@id/buttonCenter"
android:layout_centerHorizontal="true"
android:layout_centerHorizontal="true"
android:src="@drawable/arrow" />
</RelativeLayout>
```

**注意**
要了解有关 RelativeLayout 的更多信息，请参阅 Android API 指南中关于 http://d.android.com/guide/topics/ui/layout/relative.html 的讨论。

### 表 8.3 重要的 RelativeLayout 视图属性

| 属性名称（均以 android: 开头） | 适用对象 | 描述 | 值 |
|---|---|---|---|
| gravity | 父视图 | 布局中子视图的重力。 | 一个或多个由 "|" 分隔的常量。可用常量包括 top、bottom、left、right、center_vertical、fill_vertical、center_horizontal、fill_horizontal、center、fill、clip_vertical、clip_horizontal、start 和 end。 |
| layout_centerInParent | 子视图 | 在父视图内水平和垂直居中子视图。 | True 或 false。 |
| layout_centerHorizontal | 子视图 | 在父视图内水平居中子视图。 | True 或 false。 |
| layout_centerVertical | 子视图 | 在父视图内垂直居中子视图。 | True 或 false。 |
| layout_alignParentTop | 子视图 | 将子视图与父视图的顶边对齐。 | True 或 false。 |
| layout_alignParentBottom | 子视图 | 将子视图与父视图的底边对齐。 | True 或 false。 |
| layout_alignParentLeft | 子视图 | 将子视图与父视图的左边对齐。 | True 或 false。 |
| layout_alignParentRight | 子视图 | 将子视图与父视图的右边对齐。 | True 或 false。 |
| layout_alignParentStart | 子视图 | 将子视图与父视图的起始边对齐。 | True 或 false。 |
| layout_alignParentEnd | 子视图 | 将子视图与父视图的结束边对齐。 | True 或 false。 |
| layout_alignRight | 子视图 | 将子视图的右边与另一个子视图（按 ID 指定）的右边对齐。 | 视图 ID；例如，@id/Button1。 |
| layout_alignLeft | 子视图 | 将子视图的左边与另一个子视图（按 ID 指定）的左边对齐。 | 视图 ID；例如，@id/Button1。 |
| layout_alignStart | 子视图 | 将子视图的起始边与另一个子视图（按 ID 指定）的起始边对齐。 | 视图 ID；例如，@id/Button1。 |
| layout_alignEnd | 子视图 | 将子视图的结束边与另一个子视图（按 ID 指定）的结束边对齐。 | 视图 ID；例如，@id/Button1。 |

