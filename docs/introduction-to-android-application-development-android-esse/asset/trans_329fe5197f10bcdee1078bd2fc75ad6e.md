
(续)

```
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:layout_above="@id/bottom_bar"
android:layout_alignParentEnd="true"
android:layout_marginBottom="@dimen/mediumdp"
android:layout_marginEnd="@dimen/mediumdp"
android:contentDescription="@string/fab"
android:elevation="@dimen/highEle"
android:src="@android:drawable/ic_input_add"
android:tint="@color/default_fab_tint" />
```

elevation属性决定将应用于特定视图的阴影量，通过高度强调该视图的重要性。0dp高度意味着根本没有阴影，会被视为背景，而悬浮操作按钮推荐的高度为6dp，提醒用户按钮的重要性。悬浮操作按钮用于强调Activity的主要操作，例如添加或创建，这种强调通过应用高度来实现。

## 工具栏作为底部栏

在较旧版本的Android中，你可以拆分ActionBar。如果你的应用需要在ActionBar中包含操作项，而在较小屏幕上可能没有足够空间显示所有想要显示的操作，这会很有用。与其将操作项填满溢出菜单，不如选择拆分ActionBar，使其出现在应用底部以在底部栏中包含操作项。通过在应用布局底部包含一个Toolbar，可以实现相同的功能。

这里，我们看到Toolbar被定义为activity_styles_and_themes.xml文件的底部栏，它将出现在布局底部。Toolbar内部有一个LinearLayout，包含三个ImageButton，其android:src属性应用了默认的Android图标。以下是Toolbar作为底部栏的实现：

```
<android.support.v7.widget.Toolbar
    android:id="@+id/bottom_bar"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout_alignParentBottom="true"
    android:background="@color/default_toolbar"
    android:elevation="@dimen/midEle"
    android:minHeight="?attr/actionBarSize"
    android:theme="@style/Toolbar">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:background="@android:color/transparent"
        android:orientation="horizontal">

        <ImageButton
            android:id="@+id/map_button"
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:contentDescription="@string/map"
            android:src="@android:drawable/ic_dialog_map" />

        <ImageButton
            android:id="@+id/email_button"
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:contentDescription="@string/email"
            android:src="@android:drawable/ic_dialog_email" />

        <ImageButton
            android:id="@+id/info_button"
            android:layout_width="wrap_content"
            android:layout_height="match_parent"
            android:contentDescription="@string/info"
            android:src="@android:drawable/ic_dialog_info" />

    </LinearLayout>
</android.support.v7.widget.Toolbar>
```

你会注意到在图11.1中，ImageButton在Toolbar中水平排列。

## 应用品牌

要增强应用的品牌，你可能需要考虑对一些属性进行样式设置。以下是Brand.Green应用主题。注意定义的android:windowBackground属性用于控制应用背景区域的颜色；colorPrimaryDark属性用于控制状态栏颜色；colorPrimary属性用于控制ActionBar/Toolbar颜色；colorAccent属性用于为控件强调色着色；colorControlHighlight属性用于控制高亮颜色；android:textColor属性用于控制应用中文本的颜色；以及android:textColorHint颜色用于控制EditText的hint属性中TextInputLayout标签的颜色：

```
<style name="Brand.Green" parent="Brand">
    <!-- android:windowBackground colors the root background area of the app -->
    <item name="android:windowBackground">@color/theme_green_window_background</item>
    <!-- colorPrimaryDark colors the status bar -->
    <item name="colorPrimaryDark">@color/theme_green_primary_dark</item>
    <!-- colorPrimary colors the action bar and toolbar -->
    <item name="colorPrimary">@color/theme_green_primary</item>
    <!-- colorAccent colors the floating action button and accents of controls -->
    <item name="colorAccent">@color/theme_green_accent</item>
    <!-- colorControlHighlight controls the material ripple color -->
    <item name="colorControlHighlight">@color/theme_green_control_highlight</item>
    <!-- android:textColor controls the color of text in the app -->
    <item name="android:textColor">@color/theme_green_text_color</item>
    <!-- android:textColorHint controls the color of hint in the EditText -->
    <item name="android:textColorHint">@color/theme_green_primary_dark</item>
</style>
```

以下是Toolbar.Green主题。注意定义了colorBackground属性用于控制溢出菜单颜色。textColorPrimary属性控制Toolbar标题颜色，textColorSecondary属性控制溢出图标颜色，而textColor属性控制Toolbar文本颜色——在此例中——即溢出菜单中文本的颜色：

```
<style name="Toolbar.Green" parent="Toolbar">
    <!-- toolbar overflow background color controlled with colorBackground -->
    <item name="android:colorBackground">@color/theme_green_accent</item>
    <!-- toolbar title color controlled with textColorPrimary -->
    <item name="android:textColorPrimary">@color/theme_green_text_color</item>
    <!-- toolbar overflow icon color controlled with textColorSecondary -->
    <item name="android:textColorSecondary">@color/theme_green_text_color</item>
    <!-- toolbar overflow text color controlled with textColor -->
    <item name="android:textColor">@color/theme_green_toolbar_overflow_text_color</item>
</style>
```

要应用Brand.Green主题，只需将其添加到<application>标签的android:theme属性中以进行全局应用样式设置，或添加到<activity>标签中以仅为给定Activity设置样式。此处代码展示了将Brand.Green主题应用到GreenBrandActivity：

```
<activity
    android:name=".com.introtoandroid.stylesandthemes.GreenBrandActivity"
    android:label="@string/title_activity_green_brand"
    android:theme="@style/Brand.Green"/>
```

要将Toolbar.Green主题应用到Toolbar，只需将其添加到Toolbar的android:theme属性中。此处代码展示了将Toolbar.Green主题应用到green_toolbar.xml文件的Toolbar小部件：

```
android:background="@color/theme_green_primary"
android:theme="@style/Toolbar.Green"
```

请注意，我们已为Toolbar应用了背景颜色，以帮助控制品牌。

## 分隔符和间距

创建视觉吸引力应用的另一种技术是在内容布局中使用分隔符和间距。分隔符是宽度为1dp的细线，用于在内容之间创建视觉划分。间距较大，有时为8dp，利用所谓的空白区域在布局中创建划分。StylesAndThemes应用同时使用了分隔符和间距。以下是一个分隔符示例：

```
<View
    android:background="@color/layout_divider_color"
    android:layout_width="match_parent"
    android:layout_height="1dp"
    android:alpha="0.1"/>
```

以下是一个间距示例：

```
<View
    android:background="@android:color/transparent"
    android:layout_width="match_parent"
    android:layout_height="8dp"/>
```

间距使用`transparent`作为背景值，以便android:windowBackground颜色显示出来。

StylesAndThemes应用使用了多个分隔符。与其将这些属性直接应用于每个代表分隔符的View，不如在`styles.xml`文件中定义一个分隔符样式，如下所示：

```
<style name="LayoutDivider">
    <item name="android:background">@color/layout_divider_color</item>
    <item name="android:layout_width">match_parent</item>
    <item name="android:layout_height">@dimen/divider</item>
    <item name="android:alpha">0.1</item>
</style>
```

然后，在布局中，你只需添加一行代码即可实现相同效果。这是一种重用代码而非到处重复相同代码的好方法。当你需要更改样式外观时，只需在定义的样式中进行一次更改，而无需更新布局中的每个View。以下是将先前定义的样式应用到充当分隔符的View：

```
<View style="@style/LayoutDivider" />
```

## 菜单

为应用提供品牌的另一种方式是对应用显示的任何菜单进行样式设置。菜单会覆盖其他UI元素，因此除了使用互补色外，应用于菜单的任何颜色都应与应用主题具有适当的对比度。

## 应用效果

现在你已经了解如何为应用及其Activity和视图实现主题和样式，查看这些样式应用后的效果会很不错。如果你无法以彩色查看此应用，也没关系——已努力使这些主题和样式在黑白查看时具有适当的对比度，从而保持可访问性。如果你在自己的设备或模拟器上运行样式和主题应用，应该能看到应用的颜色。如果你在本书中以黑白查看结果图片，你会看到与图11.1中相同布局相比，空间的使用为该布局提供了急需的面貌更新。图11.4展示了将这些主题和样式应用到GreenBrandActivity后的效果。

## 排版

让应用脱颖而出的另一种方法是使用不同的字体。字体可以为应用提供个性。某些字体可能更适合商务或金融等严肃应用，而其他字体可能更适合
