

provider-specific class to act as the middleware. When the database is SQL Server CE, SqlCeDataAdapter is that class.

作为中间件的提供商特定类。当数据库为 SQL Server CE 时，SqlCeDataAdapter 即为该类。

Although not mandatory, it is a good practice to have a separate instance of SqlCeDataAdapter for each data table instance. If your application uses the SqlCeDataAdapter class to update the database, having a separate SqlCeDataAdapter for each table is highly recommended.

虽然不是强制性的，但为每个数据表实例使用单独的 SqlCeDataAdapter 实例是一种良好的做法。如果您的应用程序使用 SqlCeDataAdapter 类来更新数据库，则强烈建议为每个表使用单独的 SqlCeDataAdapter。

## 6.3.8.2 Using a SqlCeDataAdapter Object to Update a Database

## 6.3.8.2 使用 SqlCeDataAdapter 对象更新数据库

Remember that the SqlCeDataAdapter object lies between the DataSet object and the underlying database. The SqlCeDataAdapter object is used to pull the data from the database and place it into the data table, and it can be used to push any changes made to the data in the data table back to the database. Just as a SqlCeDataAdapter object has a SelectCommand property, it also has InsertCommand, UpdateCommand, and DeleteCommand properties, each holding a SqlCeCommand object. These commands are used to push changes made to the data tables back to the database. They are called by the SqlCeDataAdapter object's Update method. You can call them directly, but normally you let the Update method do it for you.

请记住，SqlCeDataAdapter 对象位于 DataSet 对象和底层数据库之间。SqlCeDataAdapter 对象用于从数据库拉取数据并将其放入数据表，也可以用于将对数据表中数据所做的任何更改推送回数据库。正如 SqlCeDataAdapter 对象具有 SelectCommand 属性一样，它还具有 InsertCommand、UpdateCommand 和 DeleteCommand 属性，每个属性都持有一个 SqlCeCommand 对象。这些命令用于将对数据表所做的更改推送回数据库。它们由 SqlCeDataAdapter 对象的 Update 方法调用。您可以直接调用它们，但通常让 Update 方法为您执行此操作。

Coming up with the parameterized SQL statements for these command objects may be very simple or quite difficult. It all depends on the complexity of the SELECT statement in the SelectCommand property. The SqlCeDataAdapter object can build the InsertCommand, UpdateCommand, and DeleteCommand command objects for you if you give it some help (which is provided by the SqlCeCommandBuilder class) and if all of the following conditions are true.

为这些命令对象编写参数化 SQL 语句可能非常简单，也可能相当困难。这完全取决于 SelectCommand 属性中 SELECT 语句的复杂程度。如果您给予一些帮助（由 SqlCeCommandBuilder 类提供），并且以下所有条件均为真，则 SqlCeDataAdapter 对象可以为您构建 InsertCommand、UpdateCommand 和 DeleteCommand 命令对象。

- The SelectCommand property's SELECT statement accesses just one database table.
- The table being accessed has a primary key or unique constraint.
- The columns that make up that constraint are in the SELECT clause of the SELECT statement.
- Each data element in the output of the SELECT statement can be traced back to a single data element in the database (no literals, aggregates, or functions).

- SelectCommand 属性的 SELECT 语句仅访问一个数据库表。
- 被访问的表具有主键或唯一约束。
- 构成该约束的列位于 SELECT 语句的 SELECT 子句中。
- SELECT 语句输出中的每个数据元素都可以追溯到数据库中的单个数据元素（无文字、聚合或函数）。

If your SELECT statement meets these criteria, and if you have created a SqlCeCommandBuilder object and associated it with the SqlCeDataAdapter object prior to calling the SqlCeDataAdapter object's Update method, the SqlCeCommandBuilder object builds the Insert, Update, and Delete command objects for you.

如果您的 SELECT 语句符合这些标准，并且您在调用 SqlCeDataAdapter 对象的 Update 方法之前已创建 SqlCeCommandBuilder 对象并将其与 SqlCeDataAdapter 对象关联，则 SqlCeCommandBuilder 对象会为您构建 Insert、Update 和 Delete 命令对象。

To illustrate this, we add a simple form to our project for updating category information, as shown in Figure 6.14.

为说明这一点，我们向项目中添加了一个用于更新类别信息的简单窗体，如图 6.14 所示。

![](img/2f1aa64dd495785f02701c4a6de4cd61_317_0.png)

FIGURE 6.14: The Category Modification Form

图 6.14：类别修改窗体

Listing 6.9 shows the code for this form. Most of it is familiar, consisting of creating and loading the data set and binding to the controls. New concepts in the code are the creation of the SqlCeCommandBuilder object in the Load event handler and the update-specific code in the Closing event handler.

清单 6.9 显示了此窗体的代码。其中大部分内容都很熟悉，包括创建和加载数据集以及绑定到控件。代码中的新概念是在 Load 事件处理程序中创建 SqlCeCommandBuilder 对象，以及在 Closing 事件处理程序中编写更新特定代码。

### LISTING 6.9: The Category Modification Form Class

### 清单 6.9：类别修改窗体类

```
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

        protected override void Dispose( bool disposing )
        {
            base.Dispose( disposing );
        }

        #region Windows Form Designer generated code

        // Connection string
        private string strConn =
            "Data Source=|Data Directory|\\ourProduceCo.sdf";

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
            "FROM Categories",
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

Regardless of whether you are letting the SqlCeCommandBuilder object build the adapter's three modification commands or you are building them programmatically yourself, calling the SqlCeDataAdapter object's Update method pushes changes that have been made in the data set back to the database. The Update method does this by examining the row status of each row of the data table and then executing the Insert, Update, or Delete command as necessary.

无论您是让 SqlCeCommandBuilder 对象构建适配器的三个修改命令，还是自己以编程方式构建它们，调用 SqlCeDataAdapter 对象的 Update 方法都会将数据集中所做的更改推送回数据库。Update 方法通过检查数据表中每一行的行状态，然后根据需要执行 Insert、Update 或 Delete 命令来实现此目的。

As we mentioned earlier, never call the DataTable object's AcceptChanges method just prior to calling the SqlCeDataAdapter object's Update method. The AcceptChanges method sets all row statuses to Unchanged, which means the Update method would find no rows to update.

如前所述，在调用 SqlCeDataAdapter 对象的 Update 方法之前，绝不要调用 DataTable 对象的 AcceptChanges 方法。AcceptChanges 方法将所有行状态设置为 Unchanged，这意味着 Update 方法将找不到可更新的行。

Unlike the adapter class for use with SQL Server, the SqlCeDataAdapter object does not detect conflicts when updating a database. Conflict detection prevents an application from modifying data that has been modified by some other application since the first application read the data. This ensures users that they are updating data whose values are still the values being presented to the user. In a multiuser environment, conflict detection is a very beneficial guardian; in the single-user world, it is a lot of overhead. If the user runs two applications to update the same data at the same time, the SqlCeDataAdapter object quite rightly lets the user trash his or her own updates if the user chooses to do so.

与用于 SQL Server 的适配器类不同，SqlCeDataAdapter 对象在更新数据库时不会检测冲突。冲突检测可防止应用程序修改自第一个应用程序读取数据以来已被其他应用程序修改的数据。这确保用户正在更新的数据值仍然是呈现给用户的值。在多用户环境中，冲突检测是非常有益的守护者；在单用户世界中，它则是大量的开销。如果用户同时运行两个应用程序来更新相同的数据，SqlCeDataAdapter 对象完全有理由允许用户在选择这样做时破坏他或她自己的更新。

Even though you use an adapter to bring data into a data set, using it to push changes back to the database is always optional. You can always write your own DML statements and place them into the CommandText properties of the adapter's command objects. As we mentioned, if the SELECT statement is sufficiently complex, the SqlCeCommandBuilder object cannot generate the Insert, Update, and Delete statements; you have to write them yourself.

尽管您使用适配器将数据导入数据集，但使用它将更改推送回数据库始终是可选的。您始终可以编写自己的 DML 语句，并将其放入适配器命令对象的 CommandText 属性中。如前所述，如果 SELECT 语句足够复杂，SqlCeCommandBuilder 对象无法生成 Insert、Update 和 Delete 语句；您必须自己编写它们。

You might want to write those statements yourself for additional control or application documentation reasons. Your application can always create a connection and a command object and use the command object's ExecuteNonQuery method to submit an update to a database. And for reasons we will explain in the upcoming Microsoft SQL Server section, you are more likely to provide your own updating when connected to SQL Server rather than to SQL Server CE. But first we examine one last aspect of SQL Server CE programming: obtaining information about a database's schema.

您可能希望出于额外控制或应用程序文档原因亲自编写这些语句。您的应用程序始终可以创建连接和命令对象，并使用命令对象的 ExecuteNonQuery 方法向数据库提交更新。出于我们将在即将到来的 Microsoft SQL Server 部分中解释的原因，当连接到 SQL Server 而非 SQL Server CE 时，您更有可能提供自己的更新。但首先，我们来探讨 SQL Server CE 编程的最后一个方面：获取有关数据库架构的信息。

## 6.3.9 Querying Schema Information

## 6.3.9 查询架构信息

In an environment where data is being collected from a variety of sources and stored in your data tables, knowing the schema of that data can be

在从各种来源收集数据并将其存储在数据表中的环境中，了解该数据的架构可以

