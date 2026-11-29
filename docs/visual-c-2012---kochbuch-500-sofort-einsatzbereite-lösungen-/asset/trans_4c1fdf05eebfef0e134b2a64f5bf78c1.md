

## 源代码

```
public partial class Form1 : Form
{
    ...
}
```

设置第三个单选按钮，之前的活动按钮会自动失去标记：

```
private void button1_Click(object sender, EventArgs e)
{
    radiobutton3.Checked = true;
}
```

在计算单选按钮时，您可以始终假设始终只有一个按钮被标记：

```
private void button2_Click(object sender, EventArgs e)
{
    if (radiobutton1.Checked) MessageBox.Show("RadioButton 1 gesetzt");
    else if (radiobutton2.Checked) MessageBox.Show("RadioButton 2 gesetzt");
    else if (radiobutton3.Checked) MessageBox.Show("RadioButton 3 gesetzt");
    else if (radiobutton4.Checked) MessageBox.Show("RadioButton 4 gesetzt");
}
```

另一方面，设置复选框时，其他复选框的状态将保持不变。

```
private void button3_Click(object sender, EventArgs e)
{
    checkBox3.Checked = true;
}
```

复选框的计算方式与单选按钮相同，但这里可能会依次出现多个消息框：

```
private void button4_Click(object sender, EventArgs e)
{
    if (checkBox1.Checked) MessageBox.Show("CheckBox 1 gesetzt");
    if (checkBox2.Checked) MessageBox.Show("CheckBox 2 gesetzt");
    if (checkBox3.Checked) MessageBox.Show("CheckBox 3 gesetzt");
    if (checkBox4.Checked) MessageBox.Show("CheckBox 4 gesetzt");
}
```

## 测试

启动程序并研究两种组件类型的功能！当然，组件的设置也可以直接进行。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_239_0.png)

## R79 了解 ListBox

ListBox 是 Visual Studio 中使用较频繁的标准组件之一。在本示例中，您将了解一些基本的编程技术：

- 使用多个条目填充 ListBox
- 清除 ListBox 的内容
- 删除选定的条目
- 对选定条目的读取访问
- 添加一个条目
- 搜索特定条目

所选内容绝不完整，但您肯定会高兴能将目光首先集中在最重要的事情上。

### 界面

我们的实验程序由一个 ListBox、一个 TextBox 和多个按钮组成（参见运行时视图）。在 ListBox 的属性窗口（F4）中，请进行以下设置：

- SelectionMode = One
  这样只允许选择一个条目。替代方案是 None、MultiSimple 和 MultiExtended，通过它们可以不进行选择或进行多选（通过同时按下空格键或 Shift 键）。

- Sorted = True
  条目按字母顺序排列。

### 源代码

在 ListBox 中起核心作用的是 Items 集合，它包含所有条目，其多样的属性和方法允许进行操作。您可以非常方便地在属性窗口（F4）中分配 Items 集合，这将打开一个小文本编辑器（每行一个条目），但我们希望在以下内容中通过代码来完成，并使用 Add 方法最初用十个条目填充 ListBox。

> 注意：请注意，所有集合中的条目索引原则上从零开始，因此第一个条目始终具有索引 0！

```
public partial class Form1 : Form
{
...
}
```

用 10 个条目填充 ListBox：

```
private void button1_Click(object sender, EventArgs e)
{
    ListBox1.BeginUpdate();     // Anzeige ausschalten
    for (int i = 1; i<10; i++)
    {
        ListBox1.Items.Add("Eintrag " + i.ToString());  // 10 Einträge hinzufügen
    }
    ListBox1.EndUpdate();       // Anzeige einschalten
    ListBox1.SetSelected(0, true);  // ersten Eintrag markieren
}
```

上面使用的 BeginUpdate-/EndUpdate 方法确保 ListBox 在填充期间不会反复重新显示。

要删除选定的条目，必须首先确定其索引，并将其传递给 Items 集合的 RemoveAt 方法：

```
private void button2_Click(object sender, EventArgs e)
{
    if (ListBox1.SelectedItems.Count > 0)
    {
        int i = ListBox1.SelectedIndices[0];  // Index des selektierten Eintrags
        ListBox1.Items.RemoveAt(i);
    }
}
```

请注意，SelectedIndices[0] 方法返回第一个选定条目的索引。由于 SelectionMode 属性设置为 One，自然始终只有一个选定条目。

将选定的条目复制到 TextBox：

```
private void button3_Click(object sender, EventArgs e)
{
    if (listBox1.SelectedItems.Count > 0)
    {
        textBox1.Text = listBox1.SelectedItems[0].ToString();
        listBox1.ClearSelected(); // Selektion aufheben
    }
}
```

添加单个条目：

```
private void button4_Click(object sender, EventArgs e)
{
    listBox1.Items.Add(textBox1.Text);
}
```

搜索之前在 TextBox 中输入的特定条目：

```
private void button5_Click(object sender, EventArgs e)
{
    int i = listBox1.FindString(textBox1.Text);
    if (i >= 0)
    {
        listBox1.SetSelected(i, true); // gefundenen Eintrag markieren
    }
    else
    {
        listBox1.ClearSelected();
    }
}
```

但是，只有第一个条目会被标记，其开头字符串与在 TextBox 中输入的搜索字符串匹配。

我们使用 Items 集合的 Clear 方法删除 ListBox 的完整内容：

```
private void button6_Click(object sender, EventArgs e)
{
    listBox1.Items.Clear();
}
```

## 测试

程序启动（F5）后，您现在有机会通过“摆弄”在实践中检查各个功能的效果，并与源代码进行比较。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_242_0.png)

## 备注

将 ListBox 的 MultiColumn 属性设置为 True，即可实现多列显示。但是，这样无法实现表格显示，列仅在达到底部边缘时“换行”，从而避免垂直滚动。因此，对于表格形式的多列输出，应使用 DataGridView 或 ListView，例如：

- R92 在 ListView 中显示数组

作为 Items 属性 Add 方法的替代方案，您还可以通过 ListBox 的 DataSource 属性对其进行填充，请参见：

- R81 在 ListBox/ComboBox 中显示对象

有关显示数据库内容的应用程序，请参见：

- R412 将 ListBox 绑定到 DataView

## R80 探索 ComboBox

ComboBox 与其“姐妹”ListBox 一样，是最常用的标准组件之一。在本示例中，您将了解一些基本的编程技术：

- 使用多个条目填充 ComboBox
- 清除 ComboBox 的内容
- 删除选定的条目
- 对选定条目的读取访问
- 添加一个条目
- 搜索特定条目

虽然 ComboBox 与 ListBox 有许多相似之处，但也有一些需要注意的重大区别，尤其是在访问选定条目时。

### 界面

我们的实验程序由一个 ComboBox、一个 TextBox 和多个按钮组成（参见运行时视图）。

在属性窗口（F4）中进行以下设置或检查这些设置：

- Sorted = True
  条目按字母顺序排列。

- DropDownStyle = DropDown
  这通常是外观的默认设置。另外两个值意义不大，或者最好用 ListBox 替换。

### 源代码

在 ComboBox 中，Items 集合也起着核心作用，因为它存储所有条目。您可以在属性窗口（F4）中分配 Items 集合，这将打开一个小文本编辑器（一个条目 = 一行），但我们希望在以下内容中通过代码来完成（使用 Add 方法用十个条目填充 ComboBox）。

> 注意：请注意，所有集合中的条目索引从零开始，第一个条目始终具有索引 0！

```
public partial class Form1 : Form
{
    ...
}
```

填充 ComboBox：

```
private void button1_Click(object sender, EventArgs e)
{
    comboBox1.BeginUpdate(); // Anzeige ausschalten
    for (int i = 1; i <= 10; i++)
    {
        comboBox1.Items.Add("Eintrag " + i.ToString()); // 10 Einträge hinzufügen
    }
    comboBox1.EndUpdate(); // Anzeige einschalten
    comboBox1.SelectedIndex = 0; // ersten Eintrag markieren
}
```

