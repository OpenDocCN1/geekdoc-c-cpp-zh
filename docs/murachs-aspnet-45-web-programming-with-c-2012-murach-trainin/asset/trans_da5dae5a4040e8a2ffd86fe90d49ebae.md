

## 如何使用 FormView 控件

除了 DetailsView 控件，ASP.NET 还提供了 FormView 控件。与 DetailsView 控件类似，FormView 控件旨在显示数据源中单个项目的数据。但是，如您在以下主题中将看到的，FormView 控件采用不同的方法来显示其数据。

### FormView 控件简介

图 15-12 介绍了 FormView 控件。虽然 FormView 控件与 DetailsView 控件相似，但在几个关键方面有所不同。最重要的是，FormView 控件不受 DetailsView 控件的 HTML 表格布局限制（在 DetailsView 中，每个字段都呈现为表格行）。相反，FormView 控件默认使用模板将所有字段呈现为单行。这使您可以完全控制行内字段的布局。

由于使用 FormView 控件必须使用模板字段，因此该控件可能比使用绑定字段的 DetailsView 控件更难使用。但是，如前面本章所学，您可以将 DetailsView 控件使用的绑定字段转换为模板字段，以便对其拥有更多控制权。在这种情况下，使用 FormView 控件同样容易。

当您创建 FormView 控件并将其绑定到数据源时，Web 窗体设计器会自动为您创建默认模板，如本图中第一个图像所示。然后，您可以编辑模板以实现所需的布局。为此，请从智能标记菜单中选择“编辑模板”。这会将控件置于模板编辑模式，如本图中第二个图像所示。在此处，下拉列表显示了可与 FormView 控件一起使用的各种模板。对于大多数应用程序，您只需使用 Item、EditItem 和 InsertItem 模板。

### 为 FormView 控件分配数据源后

![](img/5851b0288f4f8850a77a096ee3768af3_528_0.png)

### 处于模板编辑模式的 FormView 控件

![](img/5851b0288f4f8850a77a096ee3768af3_528_1.png)

### FormView 控件与 DetailsView 控件的区别

- DetailsView 控件可能更易于使用，但 FormView 控件提供更多格式和布局选项。
- DetailsView 控件可以使用 BoundField 元素或使用数据绑定表达式定义绑定数据字段的模板的 TemplateField 元素。FormView 控件只能使用带有数据绑定表达式的模板来显示绑定数据。
- DetailsView 控件将每个字段呈现为表格行，但 FormView 控件将模板中的所有字段呈现为单个表格行。

### 描述

- FormView 控件与 DetailsView 控件类似，但其模板使您可以更好地控制数据的显示方式。为此，数据源中的所有列都可以在单个模板中布局。
- 创建 FormView 控件并为其分配数据源后，您可以编辑控件的模板，以便按所需方式显示数据。

### 使用 Item 模板

当您使用 Web 窗体设计器创建 FormView 控件并将其绑定到数据源时，Web 窗体设计器会自动为 FormView 控件生成基本模板。例如，图 15-13 中的代码显示了典型的 Item 模板。此模板用于以只读模式显示来自数据源的数据。

如您所见，Item 模板由数据源中每个字段的文本标头和标签控件组成。每个标签控件的 Text 属性使用 Bind 或 Eval 方法进行数据绑定。Eval 方法用于不可修改的列。Products 表中的 ProductID 列就是这种情况，因为这是键列。

要控制以只读模式显示的数据的格式和布局，您可以编辑 Item 模板。为此，通常使用第 5 章中描述的 CSS。特别是，通常将文本标头浮动到标签左侧，以便标签左对齐。

请注意，如果数据源包含 Update、Delete 和 Insert 命令，则 Item 模板将包含命令按钮，允许用户编辑、删除或添加新行。虽然这些按钮是作为链接按钮创建的，但您可以轻松将其更改为常规按钮或图像按钮。

### 为 FormView 控件生成的 Item 模板

```
<asp:FormView ID="FormView1" runat="server" DataKeyNames="ProductID"
    DataSourceID="SqlDataSource2">
    <ItemTemplate>
        ProductID:
        <asp:Label ID="ProductIDLabel" runat="server"
            Text='<%# Eval("ProductID") %>' /><br />
        Name:
        <asp:Label ID="NameLabel" runat="server"
            Text='<%# Bind("Name") %>' /><br />
        ShortDescription:
        <asp:Label ID="ShortDescriptionLabel" runat="server"
            Text='<%# Bind("ShortDescription") %>' /><br />
        LongDescription:
        <asp:Label ID="LongDescriptionLabel" runat="server"
            Text='<%# Bind("LongDescription") %>' /><br />
        CategoryID:
        <asp:Label ID="CategoryIDLabel" runat="server"
            Text='<%# Bind("CategoryID") %>' /><br />
        ImageFile:
        <asp:Label ID="ImageFileLabel" runat="server"
            Text='<%# Bind("ImageFile") %>' /><br />
        UnitPrice:
        <asp:Label ID="UnitPriceLabel" runat="server"
            Text='<%# Bind("UnitPrice") %>' /><br />
        OnHand:
        <asp:Label ID="OnHandLabel" runat="server"
            Text='<%# Bind("OnHand") %>' /><br />
    </ItemTemplate>
    .
    .
    .
</asp:FormView>
```

### 描述

- 当您将 FormView 控件绑定到数据源时，Web 窗体设计器会生成一个 Item 模板，该模板包含数据源中每个列的标头文本和绑定标签。
- 每当 FormView 控件以只读模式显示时，都会呈现 Item 模板。
- Item 模板使用 Eval 和 Bind 方法为数据源中的列创建绑定表达式（参见第 13 章中的图 13-15）。
- 如果数据源包含 Update、Delete 和 Insert 命令，则生成的 Item 模板将包含 Edit、Delete 和 New 按钮。
- Web 窗体设计器还会生成 EditItem 模板和 InsertItem 模板，即使数据源不包含 Update 或 Insert 命令。有关详细信息，请参见下图。
- 您可以修改生成的模板，以便使用 CSS 控制为该模板呈现的数据的格式和布局。

### 使用 EditItem 和 InsertItem 模板

如图 15-14 所示，当您将 FormView 控件绑定到数据源时，Web 窗体设计器还会生成 EditItem 和 InsertItem 模板。这些模板用于在编辑和插入模式下显示字段，即使数据源没有 Update 或 Insert 命令，也会生成这些模板。因此，如果您的应用程序不允许编辑和插入，则可以删除这些模板。虽然此图仅显示 EditItem 模板，但 InsertItem 模板类似。

使用 FormView 控件的一个缺点是，一旦您编辑 Item 模板以按所需方式排列数据，通常会希望在 EditItem 模板和 InsertItem 模板中都提供类似的布局代码。这样，所有三种模式的布局都将相似。实现此目的的一种方法是将一个模板中的代码复制并粘贴到另一个模板中。然后，您可以进行必要的调整，例如将为 Item 模板生成的标签替换为为 EditItem 或 InsertItem 模板生成的文本框。

根据布局的复杂程度，可能需要大量工作才能使模板呈现您想要的外观。此外，如果您后来决定更改该布局，则需要对所有三个模板进行更改。不幸的是，无法避免这种工作重复。

