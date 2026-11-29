

现在，当你使用 BindingNavigator 更改所选的 Author 时，相应的标题将在 DataGridView 中显示。

```
// Fig. 22.37: Details.cs
// Using a DataGridView to display details based on a selection.
using System;
using System.Data.Entity;
using System.Linq;
using System.Windows.Forms;

namespace MasterDetail
{
   public partial class Details : Form
   {
      public Details()
      {
         InitializeComponent();
      }

      // Entity Framework DbContext
      BooksExamples.BooksEntities dbcontext =
         new BooksExamples.BooksEntities();

      // initialize data sources when the Form is loaded
      private void Details_Load(object sender, EventArgs e)
      {
         // load Authors table ordered by LastName then FirstName
         dbcontext.Authors.
            OrderBy(author => author.LastName).
            ThenBy(author => author.FirstName).
            Load();

         // specify DataSource for authorBindingSource
         authorBindingSource.DataSource =
            dbcontext.Authors.Local;
      }
   }
}
```

图 22.37 使用 DataGridView 根据选择显示详细信息。

## 22.9 地址簿案例研究

我们的最后一个示例实现了一个简单的 AddressBook 应用（示例输出见图 22.38–22.40），使用户能够对数据库 AddressBook.mdf（包含在本章示例的目录中）执行以下任务：

- 插入新联系人。
- 查找姓氏以指定字母开头的联系人。
- 更新现有联系人。
- 删除联系人。

我们用六个虚构联系人填充了数据库。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_969_0.png)

图 22.38 | 使用 BindingNavigator 的控件浏览联系人。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_969_1.png)

图 22.39 | 在“姓氏”文本框中输入搜索内容，然后按“查找”以定位姓氏以该字符串开头的联系人。只有两个姓氏以 Br 开头，因此 BindingNavigator 显示两条匹配记录中的第一条。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_969_2.png)

图 22.40 | 单击“浏览所有条目”以清除搜索并返回浏览所有联系人。

此应用不在 DataGridView 中显示数据库表，而是一次在多个文本框中显示一个联系人的详细信息。窗口顶部的 BindingNavigator 允许你控制在任何给定时间显示表格的哪一行。BindingNavigator 还允许你添加联系人和删除联系人——但仅在浏览完整联系人列表时可用。当按姓氏筛选联系人时，应用会禁用“添加新建”和“删除”按钮（我们将稍后解释原因）。单击“浏览所有条目”会再次启用这些按钮。添加一行会清空文本框，并将 Address ID 右侧的文本框设置为零，以指示文本框现在表示一条新记录。当你保存新条目时，数据库会自动将 Address ID 字段从零更改为唯一 ID 号。除非你单击“保存数据”按钮，否则不会对底层数据库进行任何更改：

![](img/0bb58a0bf8cd9ce396869b1f2d921360_970_0.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_970_1.png)

![](img/0bb58a0bf8cd9ce396869b1f2d921360_970_2.png)

## 22.9.1 创建地址簿应用的 GUI

我们稍后将讨论应用的代码。首先，你需要设置一个包含实体数据模型和 Windows Forms 应用的新解决方案。关闭你在本章前面示例中使用的 BooksExamples 解决方案。

### 步骤 1：为实体数据模型创建类库项目

执行第 22.5.1 节中的步骤，创建一个名为 AddressExample 的类库项目，该项目包含 AddressBook.mdf 数据库的实体数据模型，该数据库仅包含带有 addressID、FirstName、LastName、Email 和 PhoneNumber 列的 Addresses 表。将实体数据模型命名为 AddressModel。AddressBook.mdf 数据库位于本章示例的 Databases 文件夹中。

### 步骤 2：为 AddressBook 应用创建 Windows Forms 应用程序项目

执行第 22.5.2 节中的步骤，在 AddressExample 解决方案中创建一个名为 AddressBook 的新 Windows Forms 应用程序项目。将窗体的文件名设置为 Contacts.cs，然后将窗体的 Text 属性设置为 Address Book。将 AddressBook 项目设置为解决方案的启动项目。

### 步骤 3：将 Address 对象添加为数据源

将实体数据模型的 Address 对象添加为数据源，就像你在第 22.5.3 节的步骤 1 中对 Author 对象所做的那样。

### 步骤 4：显示每行的详细信息

在设计视图中，选择“数据源”窗口中的 Address 节点。单击 Address 节点的下拉箭头，选择“详细信息”选项，以指示 IDE 应创建一组 Label—TextBox 对，以一次显示单条记录的详细信息。

### 步骤 5：将 Address 数据源节点拖动到窗体

从“数据源”窗口将 Address 节点拖动到窗体。这将自动创建一个 BindingNavigator 以及与数据库表列对应的 Label 和 TextBox。字段按字母顺序排列。使用设计视图重新排序组件，使其顺序与图 22.38 所示一致。你还需要更改控件的 Tab 键顺序。为此，选择“视图” > “Tab 顺序”，然后按图 22.38 中出现的顺序从上到下单击文本框。

### 步骤 5：将 AddressID 文本框设置为只读

Addresses 表的 AddressID 列是一个自动递增的标识列，因此不应允许用户编辑该列中的值。选择 AddressID 的文本框，并使用“属性”窗口将其 ReadOnly 属性设置为 True。

### 步骤 6：添加控件以允许用户指定姓氏来查找

虽然 BindingNavigator 允许你浏览地址簿，但能够按姓氏查找特定条目会更方便。要向应用添加此功能，我们必须创建控件以允许用户输入姓氏，并提供事件处理程序来执行搜索。

添加一个名为 findLabel 的 Label、一个名为 findTextBox 的 TextBox 和一个名为 findButton 的 Button。将这些控件放置在名为 FindGroupBox 的 GroupBox 中，然后将其 Text 属性设置为 Find an entry by last name。将 Label 的 Text 属性设置为 Last Name:，并将 Button 的 Text 属性设置为 Find。

### 步骤 7：允许用户返回浏览数据库的所有行

为了允许用户在搜索特定姓氏的联系人后返回浏览所有联系人，请在 FindGroupBox 下方添加一个名为 browseAllButton 的 Button。将 browseAllButton 的 Text 属性设置为 Browse All Entries。

## 22.9.2 编写地址簿应用代码

出于展示目的，Contacts.cs 代码隐藏文件被分割为多个图（图 22.41–22.45）。

### 方法 RefreshContacts

如前面示例所示，我们必须连接控制 GUI 的 addressBindingSource 与与数据库交互的 DbContext。在本示例中，我们在图 22.41 的第 20 行声明 AddressEntities DbContext 对象，但在 RefreshContacts 方法（第 23–45 行）中创建它并启动数据绑定，该方法由应用中的多个其他方法调用。调用此方法时，如果 dbcontext 不为 null，则调用其 Dispose 方法，然后在第 32 行创建一个新的 AddressEntities DbContext。我们这样做是为了能够对实体数据模型中的数据重新排序。如果我们在整个程序运行期间将一个 dbcontext.Addresses 对象保留在内存中，并且用户更改了某人的姓氏或名字，那么即使顺序不正确，记录仍将保持在 dbcontext.Addresses 对象中的原始顺序。第 36–39 行按 LastName 然后 FirstName 对 Address 对象进行排序，并将对象加载到内存中。然后，第 42 行将 addressBindingSource 的 DataSource 属性设置为 dbcontext.Addresses.Local，以将内存中的数据绑定到 GUI。

