
清单编辑器是在创建应用程序时存储其初始信息的位置。此界面还包含导出应用程序的链接。在将应用提交到 Google Play 时，导出是必要的。在 Eclipse 中，有一个特定的菜单选项和向导，可加快提交过程。

图 6-13 显示了可在应用的 AndroidManifest.xml 文件中为给定应用设置的所有基本属性。最常编辑的属性是标签（Label）（图标下方显示的文本，通常在资源文件中引用）和图标（Icon）（设备启动器 UI 中显示的图标，即用户点击以启动应用的图标）。

![Manifest Application Info Editor](img/a2ee65fa12dec630c30eee1873b57f84_191_0.png)

### 图 6-13：清单应用信息编辑器

图 6-14 中显示的简洁视图是权限编辑器。在这里，你可以向应用程序添加权限请求。最常见的一个是 android.permission.INTERNET，它允许应用程序使用设备的互联网连接。这，连同 GPS 和加速度计，是你将添加到 Derby Names 应用程序的权限。

![Android Manifest Permissions Editor](img/a2ee65fa12dec630c30eee1873b57f84_192_0.png)

### 图 6-14：Android 清单权限编辑器

最后是图 6-15 中显示的 XML 编辑器。当你在其他选项卡中进行更改时，它们会在此处反映。如果你更习惯手动编辑 XML，可以使用此界面根据需要添加、更新和删除属性。

![Android Manifest XML Editor](img/a2ee65fa12dec630c30eee1873b57f84_192_1.png)

### 图 6-15：Android 清单 XML 编辑器

## Android 基础

启动应用程序有两种选择。你可以构建想要填充的布局，也可以构建用于填充布局的代码。两种都可以；这取决于你最习惯哪种。

## 创建用户界面

本节介绍 Android 自带的常用小部件，并展示可用于协调应用程序活动流程的不同布局元素示例。

## 基本 Android UI 元素

Android 中的所有基本元素都存储在 SDK 的 android.widgets 命名空间中。

最常用的元素包括：

- **按钮（Button）：** 这是一个标准按钮元素。

以下 XML 指定了 Button 小部件的布局：

```xml
<Button
    android:layout_height="wrap_content"
    android:layout_width="wrap_content"
    android:id="@+id/button"
    android:text="Click Me"
    android:onClick="btnClick" />
```

代码：此代码用于处理 XML 布局中标记的 Click 事件。

```java
public void btnClick (View view) {
    //Do Something.
}
```

- **文本视图（TextView）：** 看到这个时，我会想到文本框，但它并不是文本框。TextView 在效果上与其他语言中的标签相同。它只是一个显示文本的位置。

### 布局：

```xml
<TextView
    android:id="@+id/textview"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:text="Hello World" />
```

### 代码：

```java
TextView tvToShow = (TextView)this.findViewById(R.id.textview);
tvToShow.setText("Ta-Dah!");
```

- **编辑文本（EditText）：** 这是文本框小部件。你可以编辑文本框的内容，并在代码中保存这些值。

### 布局：

```xml
<EditText
    android:id="@+id/txtUsername"
    android:hint="Username"
    android:layout_width="fill_parent"
    android:layout_height="wrap_content" />
```

### 代码：

```java
EditText txtUserName = (EditText) findViewById(R.id.txtUsername);
String username = txtUserName.getText().toString();
```

- **复选框（CheckBox）：** 这是一个标准复选框元素。

### 布局：

```xml
<CheckBox android:id="@+id/checkbox"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="CheckBox Text" />
```

### 代码：

```java
final CheckBox checkbox = (CheckBox) findViewById(R.id.checkbox);
checkbox.setOnClickListener(new OnClickListener() {
    public void onClick(View v) {
        if (((CheckBox) v).isChecked()) {
            //It's Checked
        }
        else {
            //Not Checked
        }
    }
});
```

- **单选按钮（RadioButton）：** 这是一个标准单选按钮元素。不过，要真正发挥最大效用，你需要一个 RadioGroup。

### 布局：

```xml
<RadioGroup
    android:layout_width="fill_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">
    <RadioButton android:id="@+id/radio_uno"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="1 - Uno" />
    <RadioButton android:id="@+id/radio_dos"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="2 - Dos" />
</RadioGroup>
```

### 代码：

```java
private OnClickListener radioButtonOnClick = new OnClickListener() {
 public void onClick(View v) {
 RadioButton rb = (RadioButton) v;
 // Do with it what you will
 //rb.getText();
 }
 };

 //This assigns this event to the radio buttons.
 RadioButton radio_uno = (RadioButton) findViewById(R.id.radio_uno);
 RadioButton radio_dos = (RadioButton) findViewById(R.id.radio_dos);
 radio_uno.setOnClickListener(radio_listener);
 radio_dos.setOnClickListener(radio_listener);
```

图 6-16 显示了所有主要的 UI 小部件。

- **列表视图（ListView）：** 如果你想显示数据列表，则使用此元素。你可以重载其显示并在每行中放入许多元素，也可以只将文本项和值绑定到每个元素。诀窍是使用 ArrayAdapter<T>，其中 T 是你想要绑定的对象类型。此外，为每个项目的显示方式创建布局 XML 是一种好的策略。

### 布局：

```xml
<ListView
 android:id="@+id/listWords"
 android:layout_width="fill_parent"
 android:divider="#ddd"
 android:dividerHeight="1px"
 android:paddingLeft="10px"
 android:paddingBottom="60dp"
 android:layout_height="fill_parent" />
```

### 代码：

```java
static final String[] words = new String[] { "Hello*", "World" };
 lstWords = (ListView)findViewById(R.id.listWords);
 lstWords.setAdapter(
 new ArrayAdapter<String>(this.getApplicationContext(), R.id.list_content, words));
```

## 基本 Android 布局和视图

- **帧布局（FrameLayout）：** 这非常简单，实际上只能包含一个 UI 元素。事实上，你可以有多个元素，但默认情况下它们会相互重叠。

此处显示的示例代码在图 6-17 中呈现：

![Major UI elements all together](img/a2ee65fa12dec630c30eee1873b57f84_195_0.png)

### 图 6-16：所有主要 UI 元素合在一起

```xml
<?xml version="1.0" encoding="utf-8"?>
<FrameLayout
    android:id="@+id/frameLayout"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    xmlns:android="http://schemas.android.com/apk/res/android">
<EditText
    android:id="@+id/widget46"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="EditText"
    android:textSize="18sp" />
</FrameLayout>
```

这是一个简单的 FrameLayout，包含一个文本为“EditText”的单个 EditText 小部件。

线性布局（LinearLayout）：这会沿给定方向（水平或垂直）排列你的 UI 元素。

图 6-18 是一个线性布局，沿垂直方向包含四个连续的 TextView 小部件。

![Linear Layout](img/a2ee65fa12dec630c30eee1873b57f84_196_0.png)

![Linear Layout](img/a2ee65fa12dec630c30eee1873b57f84_196_1.png)

示例：

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    android:id="@+id/widget59"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:orientation="vertical"
    xmlns:android="http://schemas.android.com/apk/res/android">
```

```xml
<TextView
    android:id="@+id/widget60"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="#ffaa0000"
    android:layout_marginLeft="5dip"
    android:layout_marginRight="5dip"
    android:text="red" />
<TextView
    android:id="@+id/widget63"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="#ffaaaa00"
    android:layout_marginLeft="5dip"
    android:layout_marginRight="5dip"
    android:text="white" />
<TextView
    android:id="@+id/widget64"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="#ff00aa00"
    android:layout_marginLeft="5dip"
    android:layout_marginRight="5dip"
    android:text="yellow" />
<TextView
    android:id="@+id/widget65"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="#ff0000aa"
    android:layout_marginLeft="5dip"
    android:layout_marginRight="5dip"
    android:text="green" />
<TextView
    android:id="@+id/widget67"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:background="#ff00aaaa"
    android:layout_marginLeft="5dip"
    android:layout_marginRight="5dip"
    android:text="blue" />
</LinearLayout>
```

表格布局（TableLayout）：可以将其视为 HTML 中的表格，这种布局会给你这种组织形式。TableLayout 包含行和列，表示一个网格，你可以将其他 UI 元素放入其中。以下代码生成一个包含两行的表格，每行有两个单元格，并在图 6-19 中可视化：

```xml
<?xml version="1.0" encoding="utf-8"?>
<TableLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:stretchColumns="1">
    <TableRow
        android:layout_width="fill_parent"
        android:layout_height="wrap_content"
        android:padding="3dip" >
        <TextView
            android:text="Hello"
            android:padding="3dip" />
        <TextView
            android:text="World"
            android:gravity="right"
            android:padding="3dip" />
    </TableRow>
</TableLayout>
