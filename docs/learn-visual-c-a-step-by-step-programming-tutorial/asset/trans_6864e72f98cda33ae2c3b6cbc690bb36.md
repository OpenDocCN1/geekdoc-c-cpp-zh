

## PrintPreviewDialog 控件

### 在工具箱中：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1127_0.png)

### 在窗体下方（默认属性）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1127_1.png)

**PrintPreviewDialog** 控件是 Visual C# 的一个绝佳补充。它允许用户以预览模式查看打印输出。用户可以查看所有页面、格式化页面视图，并对任意页面进行放大或缩小。预览的文档也可以从此控件打印。在开发打印例程时，这也是程序员一个有用的“临时”控件。通过在预览模式下查看打印页面，而不是在打印页面上查看，在微调打印代码时可以节省许多树木。

### PrintPreviewDialog 属性：

- **Name**: 获取或设置打印预览对话框的名称（我通常将此控件命名为 **dlgPreview**）
- **AcceptButton**: 获取或设置窗体上当用户按 <Enter> 键时单击的按钮。
- **Document**: 获取或设置要预览的文档。
- **Text**: 获取或设置与此控件关联的文本。

### PrintPreviewDialog 方法：

- **ShowDialog**: 显示对话框。返回值指示用户单击了哪个按钮（确定或取消）。

要使用 **PrintDialog** 控件，我们将其添加到应用程序中，如同添加任何控件一样。它将出现在窗体下方的托盘中。添加后，我们设置一些属性，主要是 **Document**。确保为所选 **Document** 正确编写了 **PrintPage** 事件。添加代码以在需要时显示对话框。文档页面将被生成，用户可以在预览窗口中查看它。

**ShowDialog** 方法用于显示 **PrintPreviewDialog** 控件。对于名为 **dlgPreview** 的控件，适当的代码是：**dlgPreview.ShowDialog();**

显示的对话框（无文档）如下：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1128_0.png)

用户可以在预览显示的文档时使用各种布局、缩放和打印选项。完成后，用户关闭对话框控件。

### PrintPreviewDialog 控件的典型用法：

- 设置 **Name** 属性。设置 **Document** 属性。
- 使用 **ShowDialog** 方法显示对话框并查看预览的文档。

## 示例 10-6

### 打印

1. 启动一个新项目。在本项目中，您将打印出国家和首都列表，以及世界地图。向窗体添加两个按钮控件。还要添加一个打印预览对话框控件和一个打印对话框控件。设置窗体和每个对象的属性。

### Form1：

- Name frmPrinting
- FormBorderStyle FixedSingle
- StartPosition CenterScreen
- Text 打印示例

### button1：

- Name btnPreview
- Text 预览

### button2：

- Name btnPrint
- Text 打印

### printPreviewDialog1：

- Name dlgPreview

### printDialog1：

- Name dlgPrint
- AllowPrintToFile False

您的窗体现在应如下所示：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1131_0.png)

托盘中的其他控件：

![](img/da3db8c23c9184c7b36b2733f0aad18a_1131_1.png)

2. 在 LearnVCS/VCS Code/Class 10\Example 10-6 文件夹中有一个名为 world.wmf 的地图图形。将此图形复制到应用程序的 Bin\Debug 文件夹中（您可能需要先创建该文件夹）。以下代码假设地图图形位于应用程序文件夹中。我们使用 Application.StartupPath 参数来标识此文件夹。

3. 在代码窗口顶部添加此 using 语句：`using System.Drawing.Printing;`

4. 窗体级作用域声明：

```csharp
int pageNumber;
PrintDocument myDocument;
Image myImage;
const int numberCountries = 62;
const int countriesPerPage = 25;
string[] country = new string[numberCountries];
string[] capital = new string[numberCountries];
bool lastPage;
```

5. 在 frmPrinting Load 事件中使用以下代码（加载国家/首都数组和地图图像）：

```csharp
private void frmPrinting_Load(object sender, EventArgs e)
{
    // Load country/capital arrays
    country[0] = "Afghanistan"; capital[0] = "Kabul";
    country[1] = "Albania"; capital[1] = "Tirane";
    country[2] = "Australia"; capital[2] = "Canberra"; country[3] = "Austria"; capital[3] = "Vienna";
    country[4] = "Bangladesh"; capital[4] = "Dacca";
    country[5] = "Barbados"; capital[5] = "Bridgetown"; country[6] = "Belgium"; capital[6] = "Brussels";
    country[7] = "Bulgaria"; capital[7] = "Sofia";
    country[8] = "Burma"; capital[8] = "Rangoon";
    country[9] = "Cambodia"; capital[9] = "Phnom Penh"; country[10] = "China"; capital[10] = "Peking";
    country[11] = "Czechoslovakia"; capital[11] = "Prague"; country[12] = "Denmark"; capital[12] = "Copenhagen"; country[13] = "Egypt"; capital[13] = "Cairo";
    country[14] = "Finland"; capital[14] = "Helsinki"; country[15] = "France"; capital[15] = "Paris";
    country[16] = "Germany"; capital[16] = "Berlin";
    country[17] = "Greece"; capital[17] = "Athens";
    country[18] = "Hungary"; capital[18] = "Budapest"; country[19] = "Iceland"; capital[19] = "Reykjavik"; country[20] = "India"; capital[20] = "New Delhi";
    country[21] = "Indonesia"; capital[21] = "Jakarta"; country[22] = "Iran"; capital[22] = "Tehran";
    country[23] = "Iraq"; capital[23] = "Baghdad";
    country[24] = "Ireland"; capital[24] = "Dublin";
    country[25] = "Israel"; capital[25] = "Jerusalem"; country[26] = "Italy"; capital[26] = "Rome";
    country[27] = "Japan"; capital[27] = "Tokyo";
    country[28] = "Jordan"; capital[28] = "Amman";
    country[29] = "Kuwait"; capital[29] = "Kuwait";
    country[30] = "Laos"; capital[30] = "Vientiane";
    country[31] = "Lebanon"; capital[31] = "Beirut";
    country[32] = "Luxembourg"; capital[32] = "Luxembourg"; country[33] = "Malaysia"; capital[33] = "Kuala Lumpur"; country[34] = "Mongolia"; capital[34] = "Ulaanbaatar";
    country[35] = "Nepal"; capital[35] = "Katmandu";
    country[36] = "Netherlands"; capital[36] = "Amsterdam"; country[37] = "New Zealand"; capital[37] = "Wellington"; country[38] = "North Korea"; capital[38] = "Pyongyang";
    country[39] = "Norway"; capital[39] = "Oslo";
    country[40] = "Oman"; capital[40] = "Muscat";
    country[41] = "Pakistan"; capital[41] = "Islamabad"; country[42] = "Philippines"; capital[42] = "Manila"; country[43] = "Poland"; capital[43] = "Warsaw";
    country[44] = "Portugal"; capital[44] = "Lisbon";
    country[45] = "Romania"; capital[45] = "Bucharest"; country[46] = "Russia"; capital[46] = "Moscow";
    country[47] = "Saudi Arabia"; capital[47] = "Riyadh"; country[48] = "Singapore"; capital[48] = "Singapore"; country[49] = "South Korea"; capital[49] = "Seoul";
    country[50] = "Spain"; capital[50] = "Madrid";
    country[51] = "Sri Lanka"; capital[51] = "Colombo"; country[52] = "Sweden"; capital[52] = "Stockholm"; country[53] = "Switzerland"; capital[53] = "Bern";
    country[54] = "Syria"; capital[54] = "Damascus";
    country[55] = "Taiwan"; capital[55] = "Taipei";
    country[56] = "Thailand"; capital[56] = "Bangkok"; country[57] = "Turkey"; capital[57] = "Ankara";
    country[58] = "United Kingdom"; capital[58] = "London"; country[59] = "Vietnam"; capital[59] = "Hanoi";
    country[60] = "Yemen"; capital[60] = "Sana";
    country[61] = "Yugoslavia"; capital[61] = "Belgrade";
    myImage = Image.FromFile(Application.StartupPath + "\\world.wmf");
}
```

6. 将此代码添加到 btnPreview Click 事件中（设置用于预览的文档）：

```csharp
private void btnPreview_Click(object sender, EventArgs e)
{
    // preview printing
    pageNumber = 1; lastPage = false;
    // create document
    myDocument = new PrintDocument();
    myDocument.DocumentName = "World Capitals";
    myDocument.PrintPage += new PrintPageEventHandler(this.PrintPage); // preview dialog
    dlgPreview.Document = myDocument;
    dlgPreview.Text = "Countries and Capitals";
    dlgPreview.ShowDialog();
    myDocument.Dispose();
}
```

7. 将此代码添加到 btnPrint Click 事件中（设置用于打印的文档）：

```csharp
private void btnPrint_Click(object sender, EventArgs e)
{
    // do printing
    pageNumber = 1; lastPage = false;
    // create document
    myDocument = new PrintDocument();
    myDocument.DocumentName = "World Capitals";
    myDocument.PrintPage += new PrintPageEventHandler(this.PrintPage); // print dialog
    dlgPrint.Document = myDocument;
    if (dlgPrint.ShowDialog() == DialogResult.OK)
    {
        myDocument.Print();
    }
    myDocument.Dispose();
}
```

8. 创建此 PrintPage 常规方法。此代码确定每页打印的内容：

```csharp
private void PrintPage(object sender, PrintPageEventArgs e)
{
    Font printFont;
    SizeF sSize;
    int y, i, iEnd;
    float ratio;
    // here you decide what goes on each page and draw it there // print countries/capitals and map on different pages if (!lastPage)
    {
        // on first pages, put titles and countries/capitals printFont = new Font("Arial", 20, FontStyle.Bold);
        sSize = e.Graphics.MeasureString("Countries and Capitals - Page " + pageNumber.ToString(), printFont); e.Graphics.DrawString("Countries and Capitals - Page " + pageNumber.ToString(), printFont, Brushes.Black, e.MarginBounds.Left + (int)(0.5 * (e.MarginBounds.Width - sSize.Width)), e.MarginBounds.Top); // starting y position
        printFont = new Font("Arial", 14, FontStyle.Underline); y = (int)(e.MarginBounds.Top + 4 * printFont.GetHeight()); e.Graphics.DrawString("Country", printFont, Brushes.Black, e.MarginBounds.X, y); e.Graphics.DrawString("Capital", printFont, Brushes.Black, (int)
```

