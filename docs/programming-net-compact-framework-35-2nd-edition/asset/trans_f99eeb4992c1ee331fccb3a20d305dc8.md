

```csharp
SqlCeDataAdapter daptDB =
    new SqlCeDataAdapter(
    "SELECT * FROM Categories",
    "Data Source=My Documents\yourProduce.Ce.sdf");
daptDB.Fill(dsDB, "Categories");
```

当你查看代码时，似乎只创建了一个对象，即 SqlCeDataAdapter 对象，因为只有一个 new 函数调用。实际上，创建了四个对象；其中一个随后被释放，其余三个被保留。这里显示的重载构造函数根据我们提供的参数创建了一个连接对象和一个命令对象，同时也创建了数据适配器对象。对该命令对象的引用现在存储在适配器的 SelectCommand 属性中，对连接对象的引用现在存储在命令对象的 Connection 属性中。第四个对象，即数据读取器对象，被创建，用于检索行，然后被关闭和释放。

Fill 方法的第二个参数是要赋予数据集中新数据表的名称。该名称与底层数据库中的任何表名完全无关。它可能与数据库表名相同，但基于名称的选择不假设任何固有关系。

Fill 方法将连接对象保留在方法发现该对象时的状态。如果在调用方法时连接是打开的，则连接保持打开。如果在调用方法时连接是关闭的，则 Fill 方法打开连接，检索行，将它们放入数据表，然后关闭连接。

如果同名的数据表不存在，Fill 方法会创建一个新数据表。如果数据表已存在，则使用主键值来确定每个传入的行是应创建新行还是更新现有行。

此时，提出以下问题是合理的：“为什么需要一个单独的对象来在数据库和数据集之间移动数据？为什么数据表不能直接‘拉取’行，类似于 ADO Recordset 对象通过其 Open 方法将数据拉入自身的方式呢？”

数据表无法自行加载，因为它是提供程序无关的。也就是说，DataSet 和 DataTable 类不了解 SQL Server、Pocket Access 或 SQL Server CE。它们不知道如何执行诸如将底层数据类型转换为 .NET 数据类型或从底层数据源获取架构定义等任务。我们需要一个特定于提供程序的类来充当中间件。当数据库是 SQL Server CE 时，SqlCeDataAdapter 就是该类。

虽然不是强制性的，但为每个数据表实例拥有一个单独的 SqlCeDataAdapter 实例是一种良好的做法。如果您的应用程序使用 SqlCeDataAdapter 类来更新数据库，则强烈建议为每个表拥有一个单独的 SqlCeDataAdapter 对象。

## 6.3.8.2 使用 SqlCeDataAdapter 对象更新数据库

请记住，SqlCeDataAdapter 对象位于 DataSet 对象和底层数据库之间。SqlCeDataAdapter 对象用于从数据库拉取数据并将其放入数据表，也可以用于将对数据表中数据所做的任何更改推送回数据库。正如 SqlCeDataAdapter 对象具有 SelectCommand 属性一样，它还具有 InsertCommand、UpdateCommand 和 DeleteCommand 属性，每个属性都持有一个 SqlCeCommand 对象。这些命令用于将对数据表所做的更改推送回数据库。它们由 SqlCeDataAdapter 对象的 Update 方法调用。您可以直接调用它们，但通常让 Update 方法为您执行此操作。

为这些命令对象编写参数化 SQL 语句可能非常简单，也可能相当困难。这完全取决于 SelectCommand 属性中 SELECT 语句的复杂程度。如果您给予 SqlCeDataAdapter 对象一些帮助（由 SqlCeCommandBuilder 类提供），并且以下所有条件均为真，则 SqlCeDataAdapter 对象可以为您构建 InsertCommand、UpdateCommand 和 DeleteCommand 命令对象。

- SelectCommand 属性的 SELECT 语句仅访问一个数据库表。
- 被访问的表具有主键或唯一约束。
- 构成该约束的列位于 SELECT 语句的 SELECT 子句中。
- SELECT 语句输出中的每个数据元素都可以追溯到数据库中的单个数据元素（无文本、聚合或函数）。

如果您的 SELECT 语句满足这些条件，并且您在调用 SqlCeDataAdapter 对象的 Update 方法之前已创建 SqlCeCommandBuilder 对象并将其与 SqlCeDataAdapter 对象关联，则 SqlCeCommandBuilder 对象会为您构建 Insert、Update 和 Delete 命令对象。

为了说明这一点，我们向项目中添加了一个用于更新类别信息的简单窗体，如图 6.14 所示。

![](img/bf92d391bea708e23aaa0fb3cdafba5b_318_0.png)

图 6.14：类别修改窗体

清单 6.9 显示了此窗体的代码。其中大部分内容都很熟悉，包括创建和加载数据集以及绑定到控件。代码中的新概念是在 Load 事件处理程序中创建 SqlCeCommandBuilder 对象，以及在 Closing 事件处理程序中编写特定于更新的代码。

## 清单 6.9：类别修改窗体类

```csharp
using System;
using System.Data;
using System.Data.Common;
using System.Data.SqlServerCe;
using System.Drawing;
using System.Collections;
using System.ComponentModel;
using System.Windows.Forms;

namespace CreateDatabase
{
    /// <summary>
    /// Summary description for FormUpdate
    /// </summary>
    public class FormUpdate : System.Windows.Forms.Form
    {
        internal System.Windows.Forms.Panel panelCategory;
        internal System.Windows.Forms.ComboBox comboCategoryIDs;
        internal System.Windows.Forms.TextBox textCategoryName;
        internal System.Windows.Forms.Label lblCategoryName;
        internal System.Windows.Forms.TextBox textCategoryID;
        internal System.Windows.Forms.Label lblCategoryID;

        public FormUpdate()
        {
            InitializeComponent();
        }

        protected override void Dispose(bool disposing)
        {
            base.Dispose(disposing);
        }

        #region Windows Form Designer generated code

        // Connection string
        private string strConn =
            "Data Source=" + @"My Documents\\ourProduceCo.sdf";

        // The data set, adapter, table
        private DataSet dsetDB;
        private SqlCeDataAdapter daptCategories;
        private DataTable dtabCategories;

        private bool boolLoading = true;

        private void FormUpdate_Load(object sender, EventArgs e)
        {
            // Present a close box.
            this.MinimizeBox = false;

            // Create the data set.
            dsetDB = new DataSet("Produce");

            // Create the data adapter.
            daptCategories = new
            SqlCeDataAdapter("SELECT CategoryID, CategoryName " +
            " FROM Categories",
            strConn);

            // Create the command builder for the adapter.
            SqlCeCommandBuilder cbldCategories =
            new SqlCeCommandBuilder(daptCategories);

            // Create and fill the data table, and
            // save a reference to it.
            daptCategories.Fill(dsetDB, "Categories");
            dtabCategories = dsetDB.Tables["Categories"];

            // Bind the combo box with the category names.
            comboCategoryIDs.DataSource = dtabCategories;
            comboCategoryIDs.DisplayMember = "CategoryName";
            comboCategoryIDs.ValueMember = "CategoryID";
            comboCategoryIDs.SelectedIndex = 0;

            // Load labels with data table column names.
            lblCategoryID.Text = "CategoryID";
            lblCategoryName.Text = "CategoryName";

            // Bind the data table's columns to the text boxes.
            textCategoryID.DataBindings.Add
                ("Text", dtabCategories, "CategoryID");
            textCategoryName.DataBindings.Add
                ("Text", dtabCategories, "CategoryName");

            // Give the panel some tone.
            panelCategory.BackColor = Color.Beige;
            // Loading is finished.
            boolLoading = false;
            comboCategoryIDs.SelectedIndex = 0;
        }

        private void textCategoryName_Validated(object sender,
            EventArgs e)
        {
            // Force the current modification to complete.
            this.BindingContext[dtabCategories].EndCurrentEdit();
        }

        private void FormUpdate_Closing(object sender,
            CancelEventArgs e)
        {
            // Force the current modification to complete.
            this.BindingContext[dtabCategories].EndCurrentEdit();

            // Push data set changes back to the database.
            daptCategories.Update(dsetDB, "Categories");
        }
    }
}
```

无论您是让 SqlCeCommandBuilder 对象构建适配器的三个修改命令，还是自己以编程方式构建它们，调用 SqlCeDataAdapter 对象的

