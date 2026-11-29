

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_147_0.png)

## 备注

- 重载允许在一个类中定义多个方法版本，而重写则会完全或部分替换继承的方法。

- 例如，当一个方法需要拥有多个可选参数时，会使用重载。在 Visual Studio 中选择很容易，因为 IntelliSense 会显示所有重载及其签名。

- 重写用于继承。基类可以规定某个方法的实现，但每个派生类——尽管签名相同——都要解决不同的任务。这种行为称为“多态”，是核心 OOP 概念之一。

## R50 聚合与继承对比

每个“真正的”程序员都渴望用最少的编写工作量，尽可能多地重用自己的代码。前提是拥有最优的类图，在可重用性或代码继承方面，有两种基本关系：

- 聚合/组合

- 继承

在此语境下，无论我们谈论的是聚合还是组合都无关紧要，因为组合只是聚合的一种更强形式。

这里所说的继承，严格来说是指实现继承，因为 .NET 中同样可能的接口继承并不节省任何编写工作量。

> **注意：** 聚合/组合和继承在实现时都需要特定的方法，但客户端对类的使用是相同的。

在我们的示例中，这将通过一个小型人事管理系统来演示，所有人员都存储在一个集合中，该集合使用功能强大的 `Hashtable` 类的功能。

在下图中，两种变体的类图进行了对比。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_148_0.png)

类 `CPersonen` 应通过一个所谓的 `Indexer` 对集合元素提供索引式的读写访问，从而封装 `Hashtable` 的 `Item` 和 `Add` 方法。其他属性包括 `Count`（存储的人员总数）以及 `pmax`（集合中的最高索引或键值）。直接从 `Hashtable` 继承的 `Remove` 方法允许删除特定人员。

### 界面

界面的构建请参考运行时视图。

### 变体 1：带聚合的类 `CPerson` 和 `CPersonen`

为简单起见，我们在此将两个类的代码添加到了 `Form1` 类模块中。但你也可以将其拆分到一个或两个独立的类模块中。

```
using System.Collections;
...
public class CPerson
{
    public string Vorname, Nachname;
```

```
    public DateTime Geburt;
    public bool Student;
}
```

```
public class CPersonen
{
```

在 `CPersonen` 类中实例化了 `Hashtable` 类——这就是纯粹的聚合！

```
private Hashtable ht = new Hashtable(); // Aggregation!
```

为了避免为访问各个实现人员而使用特殊方法（Item(i)），我们实现了一个所谓的索引器用于索引访问。

> **注意：** 通过索引器，`CPersonen` 对象可以像数组一样进行索引！

索引器的语法与属性实现高度相似，其名称与类名相同：

```
public CPerson this[int i] // 索引器的返回值是 CPerson 类型的对象！
{
    get
    {
        if (ht.Contains(i)) return (CPerson)ht[i];
    }
    return null;
}
set
{
    if (ht.Contains(i)) ht[i] = value; // 如果键存在则覆盖
    else ht.Add(i, value); // 如果键尚未被占用则追加
}
}

public void Remove(int i)
{
    ht.Remove(i);
}
}
```

### Form1 源代码

```
public partial class Form1 : Form
{
    ...
    private CPersonen pliste = new CPersonen(); // 人员列表
    private CPerson person; // 当前人员
    private int pos = 1; // 当前位置
    private int pmax; // 人员最大数量
```

### 启动活动：

```
protected override void OnLoad(System.EventArgs e)
{
    label1.Text = pos.ToString();
    anzeigeLöschen();
    base.OnLoad(e);
}
```

得益于索引器，对当前人员的访问与对普通数组的访问无异：

```
private void anzeigen()
{
    label1.Text = pos.ToString();
    person = pliste[pos]; // 通过索引器访问！
    try
    {
        textBox1.Text = person.Vorname;
        textBox2.Text = person.Nachname;
        textBox3.Text = person.Geburt.ToString("dd.MM.yyyy");
        checkBox1.Checked = person.Student;
    }
    catch
    {
        anzeigeLöschen();
    }
}
```

### 用于清除显示的辅助例程：

```
private void anzeigeLöschen()
{
    textBox1.Text = String.Empty;
    textBox2.Text = String.Empty;
    textBox3.Text = "00.00.00";
    checkBox1.Checked = false;
}
```

### 向前翻页：

```
private void button2_Click(object sender, EventArgs e)
{
    pos++;
    anzeigen();
}
```

### 向后翻页：

```
private void button3_Click(object sender, EventArgs e)
{
    pos--;
    anzeigen();
}
```

### 回到开头：

```
private void button1_Click(object sender, EventArgs e)
{
    pos = 1;
    anzeigen();
}
```

### 回到末尾：

```
private void button4_Click(object sender, EventArgs e)
{
    pos = pmax;
    anzeigen();
}
```

### 保存当前人员：

```
private void button5_Click(object sender, EventArgs e)
{
    person = new CPerson(); // 只有实例才能被添加!!!
    person.Vorname = textBox1.Text;
    person.Nachname = textBox2.Text;
    person.Geburt = Convert.ToDateTime(textBox3.Text);
    person.Student = checkBox1.Checked;
    pliste[pos] = person; // 通过索引器访问
    if (pos > pmax) pmax = pos; // 最大键值
}
```

### 删除当前人员：

```
private void button6_Click(object sender, EventArgs e)
{
    pliste.Remove(pos);
    anzeigeLöschen();
    ...
}
```

### 测试

可以输入任意多个人员。分配的键值对应序号显示。

> **注意：** 保存不会在翻页时自动进行，你必须在翻页前点击保存按钮（否则更改将丢失）！

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_152_0.png)

只有在名字字段至少填写了内容的人员才会被保存。如果该键下已存在一个人员，则会被覆盖，否则将新建。

### 变体 2：带继承的类 `CPersonen`

作为聚合的替代方案，我们也可以这样实现 `CPersonen` 类，使其属性/方法直接从 `Hashtable` 类“继承”。

```
public class CPersonen : Hashtable  // Vererbung!
{
    public int pmax
    {
        get
        {
            int max = 0;
            foreach (int i in this.Keys)
            {
                if (i > max) max = i;
            }
            return (max);
        }
    }
}
```

遗憾的是，无法为访问各个实现人员实现索引器，因为这会导致递归。因此，我们必须使用特殊方法来实现读取和写入访问：

```
public CPerson getP(int i)
{
    if (this.Contains(i)) return ((CPerson)this[i]);
    else return null; // 否则返回 null
}

public void setP(CPerson p, int i)
{
    if (this.Contains(i)) this[i] = p; // 如果键已存在则覆盖
    else this.Add(i, p); // 如果键尚未被占用则追加
}
```

将此代码与第一种变体进行比较，你会发现不再需要实例化 `Hashtable`。相反，可以直接调用基类所需的属性和方法。

由于实现继承使得 `Hashtable` 的所有公共属性/方法在 `CPersonen` 的接口中均可用，因此 `Count` 属性和 `Remove` 方法的实现可以省略。

### Form1 源代码调整

与第一种变体（聚合）相比，除了缺少索引器外，没有发现差异，因为客户端“看到”（几乎）相同的接口。

仅读取和写入访问的实现略有不同：

```
person = pliste.getP(pos); // 读取访问
pliste.setP(person, pos); // 写入访问
```

### 测试

结果与变体 1 相同。

为了让费力输入的人员数据在关闭计算机后仍然保留，需要将其保存到文件中，请参见：

- R51 对象序列化

## R51 对象序列化

通过序列化，对象的状态被转换为字节序列，从而满足将对象（持久地）保存到二进制文件的前提条件。相反，反序列化允许从字节序列还原原始对象。

