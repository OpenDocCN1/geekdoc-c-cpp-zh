

```xml
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:text="Toggle"
android:textOff="Disabled"
android:textOn="Enabled"/>
```

这种按钮实际上不会显示 text 属性的值，尽管这是一个可以设置的有效属性。在这里，它的唯一用途是演示它不显示。你可以在图 7.7（“Disabled”）中查看此 ToggleButton 的外观。

Switch 控件（android.widget.Switch）是在 API 级别 14 中引入的，它提供与 ToggleButton 控件类似的两状态行为，只不过它不是通过点击控件在状态之间切换，而更像一个滑块。以下布局代码展示了一个带有提示（“Switch Me”）和两个状态（“Wax On”和“Wax Off”）的 Switch 控件定义：

```xml
<Switch android:id="@+id/switch1"
android:layout_width="wrap_content"
android:layout_height="wrap_content"
android:text="Switch me"
android:textOn="Wax On"
android:textOff="Wax Off"/>
```

## 使用 RadioGroup 和 RadioButton

当需要允许用户从一小组项目中仅选择一项时，通常会使用单选按钮。例如，询问性别的问题可以提供三个选项：男性、女性和未指定。同一时间只能选中其中一个选项。RadioButton 对象与 CheckBox 对象类似。它们旁边有一个文本标签，通过 text 属性设置，并且具有一个状态（选中或未选中）。不过，你可以将 RadioButton 对象分组放在 RadioGroup 中，RadioGroup 会处理强制执行其组合状态，以便同一时间只能选中一个 RadioButton。如果用户选择一个已经选中的 RadioButton，它不会变为未选中状态。不过，你可以为用户提供一个操作来清除整个 RadioGroup 的状态，使所有按钮都不被选中。

这里，我们有一个包含四个 RadioButton 对象的 RadioGroup 的 XML 布局资源（如图 7.7 所示，位于屏幕底部附近）。RadioButton 对象带有文本标签：“选项 1”、“选项 2”等等。XML 布局资源定义如下：

```xml
<RadioGroup
android:id="@+id/RadioGroup01"
android:layout_width="wrap_content"
android:layout_height="wrap_content" >
<RadioButton
    android:id="@+id/RadioButton01"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Option 1" />
<RadioButton
    android:id="@+id/RadioButton02"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Option 2" />
<RadioButton
    android:id="@+id/RadioButton03"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Option 3" />
<RadioButton
    android:id="@+id/RadioButton04"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="Option 4" />
</RadioGroup>
```

你可以通过 RadioGroup 对象处理这些 RadioButton 对象上的操作。以下示例展示了如何在 RadioGroup 内的 RadioButton 对象上注册点击事件，并设置名为 TextView01 的 TextView 的文本（该 TextView 在布局文件的其他位置定义）：

```java
final RadioGroup group = (RadioGroup) findViewById(R.id.RadioGroup01);
final TextView tv = (TextView) findViewById(R.id.TextView01);
group.setOnCheckedChangeListener(new RadioGroup.OnCheckedChangeListener() {
    public void onCheckedChanged(RadioGroup group, int checkedId) {
        if (checkedId == -1) {
            RadioButton rb = (RadioButton) findViewById(checkedId);
            if (rb != null) {
                tv.setText("You chose: " + rb.getText());
            }
        }
    }
});
```

```java
} else {
 tv.setText("Choose 1");
 } });
```

正如此布局示例所示，你不需要做任何特殊操作即可使 RadioGroup 和内部 RadioButton 对象正常工作。前面的代码说明了如何注册以在 RadioButton 选择更改时接收通知。

代码表明，通知中包含用户在布局资源文件中定义的特定 RadioButton 的资源标识符。要利用此功能做一些有趣的事情，你需要在此资源标识符（或文本标签）与代码中对应的功能之间提供映射。在示例中，我们查询所选按钮，获取其文本，并将其文本分配给屏幕上的另一个 TextView 控件。

如前所述，可以清除整个 RadioGroup，使所有 RadioButton 对象都不被选中。以下示例演示了如何响应 RadioGroup 外部的按钮点击来执行此操作：

```java
final Button clearChoice = (Button) findViewById(R.id.Button01);
clearChoice.setOnClickListener(new View.OnClickListener() {
 public void onClick(View v) {
 RadioGroup group = (RadioGroup) findViewById(R.id.RadioGroup01);
 if (group != null) {
 group.clearCheck();
 }
 }
 });
```

调用 clearCheck() 方法的操作会触发对 onCheckedChangedListener() 回调方法的调用。这就是为什么我们必须确保收到的资源标识符是有效的。在调用 clearCheck() 方法后立即，它不是一个有效的标识符，而是被设置为值 -1，以指示当前没有 RadioButton 被选中。

> **提示**
> 你也可以使用 RadioGroup 内单个 RadioButton 上的特定点击处理程序来处理 RadioButton 点击。其实现与常规 Button 控件类似。

## 使用选择器从用户那里获取日期、时间和数字

Android SDK 提供了一些用于从用户那里获取日期、时间和数字输入的控件。第一个是 DatePicker 控件（见图 7.8，顶部）。它可以用于从用户那里获取月份、日期和年份。

DatePicker 的基本 XML 布局资源定义如下：

```xml
<DatePicker
    android:id="@+id/DatePicker01"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:calendarViewShown="false"
    android:datePickerMode="spinner"
    android:spinnersShown="true"/>
```

> **提示**
> 如果要控制用户可以从 DatePicker 中选择的最小或最大日期，可以在布局文件中设置 android:minDate 或 android:maxDate 值，也可以使用 setMinDate() 或 setMaxDate() 以编程方式设置这些值。

![](img/931f28a06e14c31e8292242490ebd567_201_0.png)

图 7.8 日期和时间控件。

从本示例可以看出，一些属性有助于控制选择器的外观。在使用 API 级别 11 及更高版本时，将 calendarViewShown 属性设置为 true 会显示完整的日历（包括周数），但可能会占用比你允许的更多空间。不过，可以在示例代码中尝试一下，看看效果如何。

datePickerMode 属性是在 API 级别 21 中添加的。添加此属性是因为在使用 Material 主题时，日历布局默认已配置，因此将值设置为 spinner 会强制使用 spinner。与许多其他控件一样，你的代码可以注册以在日期更改时接收方法调用。你可以通过实现 onDateChanged() 方法来做到这一点：

```java
final DatePicker date = (DatePicker) findViewById(R.id.DatePicker01);
Calendar cal = Calendar.getInstance();
date.init(2015, 7, 17,
new DatePicker.OnDateChangedListener() {
public void onDateChanged(DatePicker view, int year,
int monthOfYear, int dayOfMonth) {
Calendar calendar = Calendar.getInstance();
calendar.set(year, monthOfYear, dayOfMonth,
time.getCurrentHour(), time.getCurrentMinute());
text.setText(calendar.getTime().toString());
}
});
```

前面的代码通过调用 DatePicker.init() 方法设置 DatePicker.OnDateChangedListener。DatePicker 控件被初始化为特定日期（注意月份字段是从零开始的，因此五月是月份号 4，而不是 5）。在我们的示例中，一个 TextView 控件被设置为用户在 DatePicker 控件中输入的日期值。

TimePicker 控件（如图 7.8 底部所示）与 DatePicker 控件类似。它也没有任何独特的属性。但是，要在值更改时注册方法调用，你需要调用更传统的 TimePicker.setOnTimeChangedListener() 方法，如下所示：

```java
time.setOnTimeChangedListener(new TimePicker.OnTimeChangedListener() {
public void onTimeChanged(TimePicker view, int hourOfDay, int minute) {
Calendar calendar = Calendar.getInstance();
calendar.set(calendar.get(Calendar.YEAR),
calendar.get(Calendar.MONTH),
calendar.get(Calendar.DAY_OF_MONTH),
hourOfDay, minute);
```

