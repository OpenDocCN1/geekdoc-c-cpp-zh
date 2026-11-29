
{
    FtpWebRequest req = null;
    FtpWebResponse resp = null;
    try
    {
        req = (FtpWebRequest)WebRequest.Create(URL);
        req.Credentials = new NetworkCredential(lk, pw);
```

设置要执行的操作：

```
req.Method = WebRequestMethods.Ftp.DeleteFile;
resp = (FtpWebResponse)req.GetResponse();
toolStripStatusLabel1.Text = "Datei wurde gelöscht!";
}
```

常规退出：

```
catch (UriFormatException ex)
{
    toolStripStatusLabel1.Text = ex.Message;
}
catch (WebException ex)
{
    toolStripStatusLabel2.Text = ex.Message;
}
finally
{
    if (resp != null) resp.Close();
}
```

注意：与列出、上传和下载不同，删除操作不涉及数据传输，即该操作完全在 FTP 服务器上运行。

## 操作功能

方法的调用想必无需特别说明。

- 列出：

```
private void button1_Click(object sender, EventArgs e)
{
    listBox1.Items.Clear();
    listFTP(textBox1.Text, textBox2.Text, textBox3.Text);
}
```

- ListBox 选择更改：

```
private void listBox1_SelectedIndexChanged(object sender, EventArgs e)
{
    textBox1.Text = listBox1.SelectedItems[0].ToString();
}
```

- 下载：

```
private void button2_Click(object sender, EventArgs e)
{
    downloadFTP(textBox1.Text, textBox2.Text, textBox3.Text);
}
```

### 上传：

```
private void button3_Click(object sender, EventArgs e)
{
    if (openFileDialog1.ShowDialog() == DialogResult.OK)
    {
        uploadFTP(openFileDialog1.FileName, textBox1.Text +
        Path.GetFileName(openFileDialog1.FileName),
        textBox2.Text, textBox3.Text);
    }
}
```

### 删除：

```
private void button4_Click(object sender, EventArgs e)
{
    if (MessageBox.Show("Wollen Sie die Datei wirklich löschen?", "Achtung",
    MessageBoxButtons.YesNo, MessageBoxIcon.Warning) == DialogResult.Yes)
        deleteFTP(textBox1.Text, textBox2.Text, textBox3.Text);
}
```

## 程序测试

最好不要在本地测试该程序，而是使用你在某个互联网服务提供商处运营的自己的主页进行测试。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1464_0.png)

为此，请输入用于 FTP 访问的 URL（例如 ftp://www.doko-buch.de/）以及你的凭据（用户名、密码），然后单击 **List 按钮**。经过一段时间的延迟后，**ListBox** 中将显示所有文件和目录。单击某个目录，URL 将发生变化，再次单击 **List** 按钮后，将显示目录内容。

选择一个文件并单击 **Download** 按钮。URL 将自动补全，并弹出文件对话框 **“另存为”**，提示你输入目标目录。状态栏会告知你操作是否成功完成，或是否发生了错误。

上传或删除文件时，操作方式类似。每次操作时请注意 URL 是否正确，并根据需要进行更正！

例如，如果你删除了文件 **Bild8.jpg**，并想通过 **List** 按钮确认操作是否成功，那么自然需要事先更正 URL（使用 ftp://www.doko-buch.de/ 而不是 ftp://www.doko-buch.de/Bild8.jpg）。

## 备注

- 此处描述的 FTP 客户端仅提供最小功能（**ListDirectory**、**DownloadFile**、**UploadFile**、**DeleteFile**）。主要目的是演示最重要的 FTP 类。未显示，但原则上实现方式相同的功能有 **AppendFile**、**MakeDirectory**、**ListDirectoryDetails**、**RemoveDirectory** 和 **Rename**。

- 为了构建功能更全面的 FTP 客户端，建议将 **ListBox** 替换为更复杂的控件（例如 **ListView**），并加入拖放功能。

## R497 求解线性方程组

求解 **线性方程组** 是数学基础教育的一部分，此外也是数值数学的一个重要分支。然而，此处该主题仅作为一种手段，因为本文的主要目的是开发一个自定义控件，该控件封装了一个由 **TextBox** 控件组成的数组（一维或二维），并派生自 **UserControl** 类。

> **注意**：当需要将多个 Windows Forms 控件的功能组合到单个可重用单元中时，从基类 **UserControl** 继承尤其有利。

1 如果你不是从 **UserControl** 而是从 **Control** 类继承，则必须从头开始重新创建整个功能！

## 简单理论

至今，求解线性方程组仍没有比“古老的”高斯算法更简单、更好的方法。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1466_0.png)

如上述程序流程图（PAP）所示，该过程可分为两个主要周期：

- 消元
- 回代

由于包含三层相互嵌套的循环，消元周期消耗最多的计算时间。逐步消去一个又一个未知数，直到方程组最终“收缩”为一阶剩余矩阵，从而可以求出 x1 的值。

随后的回代利用已计算的 x 值，将其逐步代入下一个更高阶的方程组，从而求出另一个 x 值。在此过程中，GLS 的右侧会被找到的 x 值覆盖，因此求解不需要额外的存储空间。

> 注意：求解过程中存在的问题是除以方程组的主对角线元素。A(k,k) 不得为零，否则算法（连同程序）必然会“崩溃”。为避免此类灾难，应在开始时重新排列输入方程的顺序，使所有主对角线元素都具有非零值。

## 组件 CTBMatrix

打开一个新项目作为普通的 Windows Forms 应用程序，选择菜单项“项目|添加用户控件...”。为控件起一个比默认 UserControl1 更有意义的名称，例如 CTBMatrix。

```
public partial class CTBMatrix : UserControl // !!!
{
    Die Anzahl der Zeilen und Spalten der Matrix als Zustandsvariablen:
    private int zmax, smax;
    Dem Konstruktor werden die folgenden Parameter übergeben:
    x0,y0 = linke obere Ecke der Matrix,
    b, h = Breite und Höhe einer einzelnen TextBox,
    zmax = Anzahl der Zeilen und Spalten der Matrix.
    public CTBMatrix(int x0, int y0, int b, int h, int zm, int sm)
    {
        int count = 0;
        zmax = zm; smax = sm;    // Zähler zum Durchnummerieren
        for (int z = 0; z < zmax; z++)
        for (int s = 0; s < smax; s++)
        {
            TextBox tb = new TextBox();
            tb.Bounds = new Rectangle(new Point(x0 + s * b, y0 + z * h), new Size(b, h));
            tb.Font = new Font("Arial", 8);
            tb.TextAlign = HorizontalAlignment.Center;
            count += 1;
            tb.Name = "TextBox" + count.ToString();
            tb.Text = tb.Name;
            this.Controls.Add(tb);
        }

        Dem Size-Objekt wird hier die rechte untere Ecke der Komponente übergeben:
        this.Size = new System.Drawing.Size(x0 + smax * b, y0 + zmax * h);
        this.Name = "CTBMatrix";
    }

    Der zweidimensionale Zugriff (wie es sich gehört über einen Indexer):
    public double this[int z, int s]
    {
        get
        {
            int n = (z-1) * smax + s;
            TextBox tb = (TextBox) this.Controls[n-1];
            return Convert.ToDouble(tb.Text);
        }
        set
        {
            int n = (z-1) * smax + s;
            TextBox tb = (TextBox) this.Controls[n-1];
            tb.Text = value.ToString();
        }
    }

    Die Überladung des Indexers für den eindimensionalen Zugriff:
    public double this[int z]
    {
        get
        {
            TextBox tb = (TextBox) this.Controls[z-1];
            return Convert.ToDouble(tb.Text);
        }
        set
        {
            TextBox tb = (TextBox) this.Controls[z-1];
            tb.Text = value.ToString();
        }
    }
}
```
