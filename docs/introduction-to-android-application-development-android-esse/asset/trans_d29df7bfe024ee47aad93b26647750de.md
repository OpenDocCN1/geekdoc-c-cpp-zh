

## 表 8.3. 续

| 属性名称（均以 android: 开头） | 适用于 | 描述 | 值 |
|---|---|---|---|
| layout_alignTop | 子 View | 将子 View 的顶边与由 ID 指定的另一个子 View 的顶边对齐。 | 一个 View ID；例如，@id/Button1。 |
| layout_alignBottom | 子 View | 将子 View 的底边与由 ID 指定的另一个子 View 的底边对齐。 | 一个 View ID；例如，@id/Button1。 |
| layout_above | 子 View | 将子 View 的底边置于由 ID 指定的另一个子 View 的上方。 | 一个 View ID；例如，@id/Button1。 |
| layout_below | 子 View | 将子 View 的顶边置于由 ID 指定的另一个子 View 的下方。 | 一个 View ID；例如，@id/Button1。 |
| layout_toLeftOf | 子 View | 将子 View 的右边置于由 ID 指定的另一个子 View 的左侧。 | 一个 View ID；例如，@id/Button1。 |
| layout_toRightOf | 子 View | 将子 View 的左边置于由 ID 指定的另一个子 View 的右侧。 | 一个 View ID；例如，@id/Button1。 |

## 使用 FrameLayout

FrameLayout 视图旨在显示子 View 项目的堆栈。您可以向此布局添加多个视图，但每个 View 都从布局的左上角绘制。您可以使用此功能在同一区域内显示多个图像，如图 8.4 所示，布局的大小以堆栈中最大的子 View 为准。

您可以在 android.widget.FrameLayout.LayoutParams 中找到 FrameLayout 子 View 控件可用的布局属性。表 8.4 描述了特定于 FrameLayout 视图的一些重要属性。

以下是一个带有 FrameLayout 和两个子 View 控件（均为 ImageView 控件）的 XML 布局资源示例。先绘制绿色矩形，然后在其上绘制红色椭圆。绿色矩形较大，因此它定义了 FrameLayout 的边界：

### 图 8.4 FrameLayout 用法示例。

![](img/931f28a06e14c31e8292242490ebd567_229_0.png)

```
<FrameLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@id/FrameLayout01"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:layout_gravity="center">
    <ImageView
        android:id="@+id/ImageView01"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/green_rect"
        android:contentDescription="@string/green_rect"
        android:minHeight="300dp"
        android:minWidth="300dp" />
    <ImageView
        android:id="@+id/ImageView02"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:src="@drawable/red_oval"
        android:contentDescription="@string/red_oval"
        android:minHeight="150dp"
        android:minWidth="150dp"
        android:layout_gravity="center" />
</FrameLayout>
```

## 表 8.4 重要的 FrameLayout 视图属性

| 属性名称（均以 android: 开头） | 适用于 | 描述 | 值 |
| :--- | :--- | :--- | :--- |
| foreground | 父 View | 用于在内容上绘制的可绘制对象。 | 可绘制资源。 |
| foregroundGravity | 父 View | 前景可绘制对象的重力。 | 一个或多个由 "|" 分隔的常量。可用常量包括 top、bottom、left、right、center_vertical、fill_vertical、center_horizontal、fill_horizontal、center、fill、clip_vertical 和 clip_horizontal。 |
| measureAllChildren | 父 View | 将布局大小限制为所有子视图或仅设置为 VISIBLE 的子视图（而非设置为 INVISIBLE 的子视图）。 | True 或 false。 |
| layout_gravity | 子 View | 描述父级中子 View 的重力常量。 | 一个或多个由 "|" 分隔的常量。可用常量包括 top、bottom、left、right、center_vertical、fill_vertical、center_horizontal、fill_horizontal、center、fill、clip_vertical、clip_horizontal、start 和 end。 |

## 使用 TableLayout

TableLayout 视图将子项组织为行，如图 8.5 所示。您可以使用 TableRow 布局 View（本质上是水平排列的 LinearLayout）为表格的每一行添加单个 View 控件。TableRow 的每一列可以包含一个 View（或带有子 View 控件的布局）。您按添加顺序将添加到 TableRow 的 View 项放置在列中。您可以指定列号（从零开始）以根据需要跳过列（图 8.5 所示的底行演示了这一点）；否则，View 控件将放置在右侧的下一列。列会缩放到该列中最大 View 的大小。如果您希望 View 占据整行，也可以使用普通 View 控件代替 TableRow 元素。

您可以在 android.widget.TableLayout.LayoutParams 中找到 TableLayout 子 View 控件可用的布局属性。您可以在 android.widget.TableRow.LayoutParams 中找到 TableRow 子 View 控件可用的布局属性。表 8.5 描述了特定于 TableLayout 控件的一些重要属性。

以下是一个带有 TableLayout（包含两行，即两个 TableRow 子对象）的 XML 布局资源示例。TableLayout 设置为将列拉伸到屏幕宽度的大小。

![](img/931f28a06e14c31e8292242490ebd567_231_0.png)

### 图 8.5 TableLayout 用法示例。

## 表 8.5 重要的 TableLayout 和 TableRow 视图属性

| 属性名称（均以 android: 开头） | 适用于 | 描述 | 值 |
| :--- | :--- | :--- | :--- |
| collapseColumns | TableLayout | 要折叠的列索引的逗号分隔列表（从零开始）。 | 字符串或字符串资源；例如，"0,1,3,5"。 |
| shrinkColumns | TableLayout | 要收缩的列索引的逗号分隔列表（从零开始）。 | 字符串或字符串资源。对所有列使用 *；例如，"0,1,3,5"。 |
| stretchColumns | TableLayout | 要拉伸的列索引的逗号分隔列表（从零开始）。 | 字符串或字符串资源。对所有列使用 *；例如，"0,1,3,5"。 |
| layout_column | TableRow 子 View | 此子 View 应显示的列索引（从零开始）。 | 整数或整数资源；例如，1。 |
| layout_span | TableRow 子 View | 此子 View 应跨越的列数。 | 大于或等于 1 的整数或整数资源；例如，3。 |

第一个 TableRow 有三列；每个单元格都有一个 Button 对象。第二个 TableRow 将仅将一个 Button 控件显式放入第二列：

```
<TableLayout xmlns:android=
    "http://schemas.android.com/apk/res/android"
    android:id="@+id/TableLayout01"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center_vertical"
    android:stretchColumns="*">
<TableRow
    android:id="@+id/TableRow01"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
<Button
    android:id="@+id/ButtonLeft"
    style="?android:button"
    android:text="Left Door" />
<Button
    android:id="@+id/ButtonMiddle"
    style="?android:button"
    android:text="Middle Door" />
<Button
    android:id="@+id/ButtonRight"
    style="?android:button"
    android:text="Right Door" />
</TableRow>
<TableRow
    android:id="@+id/TableRow02"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <Button
        android:id="@+id/ButtonBack"
        style="?android:button"
        android:text="Go Back"
        android:layout_column="1" />
</TableRow>
</TableLayout>
```

## 使用 GridLayout

GridLayout 于 Android 4.0（API 级别 14）引入，它在网格内组织其子项。但不要将其与 GridView 混淆；此布局网格是动态创建的。与 TableLayout 不同，GridLayout 中的子 View 控件可以跨行和列，并且在布局渲染方面更扁平、更高效。事实上，正是 GridLayout 的子 View 控件告诉布局子视图应放置的位置。图 8.6 显示了一个带有五个子控件的 GridLayout 示例。

您可以在 android.widget.GridLayout.LayoutParams 中找到 GridLayout 子视图控件可用的布局属性。表 8.6 描述了特定于 GridLayout 控件的一些重要属性。

以下是一个带有 GridLayout 视图的 XML 布局资源示例，结果为四行四列。每个子控件占据一定数量的行和列。由于默认跨度属性值为 1，我们仅在元素将占据多行或多列时进行指定。例如，第一个 TextView

