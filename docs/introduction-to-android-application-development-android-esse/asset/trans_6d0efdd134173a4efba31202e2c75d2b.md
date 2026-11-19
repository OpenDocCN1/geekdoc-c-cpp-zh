

![](img/931f28a06e14c31e8292242490ebd567_193_0.png)

图 7.6 使用 Spinner 控件过滤选项。

一次只允许选择一个项目，当选择一个项目时，弹出窗口会消失。

这里有几点需要注意。首先，entries 属性被设置为字符串数组资源的值，这里称为 @array/colors。其次，prompt 属性被定义为字符串资源。与其他一些字符串属性不同，这个属性必须是字符串资源。当 Spinner 控件打开且显示所有选择时，会显示提示。可以使用提示来告诉用户可以选择哪些类型的值。

因为 Spinner 控件不是 TextView，而是一组 TextView 对象，所以你不能直接从它请求所选文本。相反，你必须检索特定的所选选项（每个都是 TextView 控件），并直接从中提取文本：

```
final Spinner spin = (Spinner) findViewById(R.id.spinner1);
TextView textSel = (TextView) spin.getSelectedView();
String selectedText = textSel.getText().toString();
```

或者，我们本可以调用 getSelectedItem()、getSelectedItemIndex() 或 getSelectedItemId() 方法来处理其他形式的选择。

## 使用按钮和开关允许简单的用户选择

其他常见的用户界面元素是按钮和开关。在本节中，你将了解 Android SDK 提供的不同类型的按钮和开关。这些包括基本 Button、CheckBox、ToggleButton 和 RadioButton。

- 基本 Button 通常用于执行某种操作，例如提交表单或确认选择。基本 Button 控件可以包含文本或图像标签。
- CheckBox 是一个具有两种状态（选中和未选中）的按钮。你通常使用 CheckBox 控件来打开或关闭某个功能，或从列表中选择多个项目。
- ToggleButton 与 CheckBox 类似，但用于以可视方式显示状态。切换的默认行为类似于电源开/关按钮。
- Switch 与 CheckBox 类似，因为它是一个两状态控件。控件的默认行为类似于可以在“开”和“关”位置之间移动的滑动开关。
- RadioButton 提供对某个项目的选择。将 RadioButton 控件分组到名为 RadioGroup 的容器中，使开发人员可以强制每次只选中一个 RadioButton。

你可以在图 7.7 中找到每种控件的示例。

### 使用基本按钮

android.widget.Button 类在 Android SDK 中提供了基本 Button 实现。在 XML 布局资源中，按钮使用 Button 元素指定。基本 Button 的主要属性是文本字段。这是出现在按钮面中央的标签。你通常使用基本 Button 控件来制作带有“确定”、“取消”或“提交”等文本的按钮。

**提示** 你可以在 Android 系统资源字符串中找到许多常见的应用程序字符串值，这些字符串在 android.R.string 中公开。有用于常见按钮文本的字符串，例如“是”、“否”、“确定”、“取消”和“复制”。有关系统资源的更多信息，请参见第 6 章，“管理应用程序资源”。

以下 XML 布局资源文件显示了典型的 Button 控件定义：

```
<Button
    android:id="@+id/basic_button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Basic Button"/>
```

![](img/931f28a06e14c31e8292242490ebd567_195_0.png)

图 7.7 各种类型的 Button 控件。

**提示** 按钮的一种流行样式方法是无边框按钮。要创建没有边框的按钮，只需在布局文件中将 Button 的 style 属性设置为 style: “?android:attr/borderlessButtonStyle”。要了解有关样式化按钮的更多信息，请参见 http://d.android.com/guide/topics/ui/controls/button.html#Style。

如果没有处理点击事件的代码，Button 控件除了动画之外不会执行任何操作。以下是处理基本 Button 点击并在屏幕上显示 Toast 消息的代码示例：

```
setContentView(R.layout.Buttons);
final Button basicButton = (Button) findViewById(R.id.basic_button);
basicButton.setOnClickListener(new View.OnClickListener() {
    public void onClick(View v) {
        Toast.makeText(ButtonsActivity.this,
                "Button clicked", Toast.LENGTH_SHORT).show();
    }
});
```

**提示** Toast（android.widget.Toast）是一种类似对话框的简单消息，显示一秒钟左右后消失。Toast 消息对于向用户提供非必要的确认消息很有用，也非常适合调试。图 7.7 显示了一个显示文本“Image button clicked”的 Toast 消息示例。

要处理按下 Button 控件时的点击事件，我们首先通过其资源标识符获取 Button 的引用。接下来，调用 setOnClickListener() 方法。它需要 View.OnClickListener 类的有效实例。提供此实例的简单方法是在方法调用中直接定义实例。这需要实现 onClick() 方法。在 onClick() 方法中，你可以自由执行所需的任何操作。在这里，我们只是向用户显示一条消息，告诉他们按钮确实被点击了。

主要标签为图像的类似按钮的控件是 ImageButton。就大多数目的而言，ImageButton 与基本 Button 几乎完全相同。点击操作的处理方式相同。主要区别在于，你可以将其 src 属性设置为图像。以下是 XML 布局资源文件中 ImageButton 定义的示例：

```
<ImageButton
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:id="@+id/image_button"
    android:src="@drawable/droid"
    android:contentDescription="@string/droidSketcher"/>
```

在这种情况下，引用了一个小的可绘制资源。请参阅图 7.7 以查看这个“Android”按钮的外观。（它位于基本按钮的右侧。）

**提示** 你还可以使用 onClick XML 属性在 Activity 类中设置点击方法的名称并以这种方式实现它。只需使用此属性指定 Activity 类的点击方法的名称——android:onClick="myMethod"——并定义一个接受单个 View 参数的 public void 方法并实现你的点击处理。

### 使用 CheckBox 和 ToggleButton 控件

CheckBox 按钮通常用于用户可以选择多个项目的列表中。Android CheckBox 包含一个出现在复选框旁边的文本属性。因为 CheckBox 类派生自 TextView 和 Button 类，所以大多数属性和方法的行为方式相似。

以下是带有默认显示文本的简单 CheckBox 控件的 XML 布局资源定义：

```xml
<CheckBox
    android:id="@+id/checkbox"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Check me?"/>
```

以下示例展示了如何以编程方式检查按钮的状态，以及如何更改文本标签以反映更改：

```java
final CheckBox checkButton = (CheckBox) findViewById(R.id.checkbox);
checkButton.setOnClickListener(new View.OnClickListener() {
    public void onClick(View v) {
        CheckBox cb = (CheckBox) findViewById(R.id.checkbox);
        cb.setText(cb.isChecked() ?
            "This option is checked" :
            "This option is not checked");
    }
});
```

这与基本 Button 控件类似。CheckBox 控件会自动显示选中或未选中的状态。这使我们可以处理应用程序中的行为，而不必担心按钮应该如何表现。布局显示文本最初是一种方式，但用户点击按钮后，文本会根据选中状态更改为两种不同的内容之一。你可以在图 7.7（中间）中查看此 CheckBox 被点击（并且文本已更新）后的显示效果。

ToggleButton 在行为上与 CheckBox 类似，但通常用于显示或更改某事物的“开”或“关”状态。与 CheckBox 类似，它具有一个状态（选中或未选中）。与 CheckBox 类似，更改 ToggleButton 上显示内容的操作由系统处理。与 CheckBox 不同，它不在旁边显示文本。相反，它有两个文本字段。第一个属性是 textOn，即当其选中状态为开时显示在 ToggleButton 上的文本。第二个属性是 textOff，即当其选中状态为关时显示在 ToggleButton 上的文本。这些的默认文本分别为“ON”和“OFF”。

以下布局代码显示了一个 `ToggleButton` 控件的定义，该控件根据按钮的状态显示“Enabled”或“Disabled”：

```xml
<ToggleButton
    android:id="@+id/toggle_button"
```

