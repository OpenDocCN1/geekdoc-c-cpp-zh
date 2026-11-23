

现在可以在浏览器中打开该页面以选择房间预订，如图 40-17 所示。

## 排序和编辑

开箱即用，GridView 支持排序、分页和编辑，具体取决于数据源的功能。例如，本章前面，图 40-14 显示了 EntityDataSource 的编辑功能：自动插入、更新和删除。选择此项后，可以使用 GridView 启用编辑和删除（参见图 40-18）。

![](img/9fdff676649c44eb6299d9627f96c2c3_1321_0.png)

![](img/9fdff676649c44eb6299d9627f96c2c3_1321_1.png)

### 图 40-17

### 图 40-18

使用 GridView 设置这些选项会设置 AllowPaging 和 AllowSorting 属性，并添加带有 Delete、Edit 和 Select 按钮的 CommandField 列：

```asp
<asp:GridView ID="GridView1" runat="server" DataSourceID="EntityDataSource2"
    AllowPaging="True" AllowSorting="True"
    AutoGenerateColumns="False">
    <Columns>
        <asp:CommandField ShowDeleteButtons="True" ShowEditButton="True"
            ShowSelectButton="True" />
    </Columns>
</asp:GridView>
```

GridView 只是在标题中使用属性的名称（Id、ReservedFrom、ReservedTo、Contact），并在只读模式下使用 Label 控件，在编辑模式下使用 TextBox 控件，如图 40-19 所示。单击 Edit 按钮时，行将切换到编辑模式。在编辑模式下，TextBox 控件绑定到数据。更改那里的值也会更改 Entity Framework 对象上下文中的实体。单击 Update 会调用对象上下文的 SaveChanges 方法并将更改写入数据库。

| 编辑 | 删除 | 选择 | ID | 预订开始 | 预订结束 | 联系人 | 房间 ID |
|---|---|---|---|---|---|---|---|
| 更新 | 取消 | | 2 | 6/2/2013 3:00:00 PM | 6/2/2013 7:00:00 PM | Stephen | 2 |
| 编辑 | 删除 | 选择 | 3 | 5/14/2013 9:00:00 AM | 5/14/2013 7:00:00 PM | Angela | 2 |

### 图 40-19

## 自定义列

默认情况下会显示所有属性。至少应更改标题，且 Id 列在编辑模式下应保持只读。通过打开字段编辑器可以轻松进行此类自定义，如图 40-20 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1322_0.png)

### 图 40-20

与自动生成字段不同，您可以选择应显示的字段。可以配置这些字段的许多方面，包括标题信息和标题图像、页脚文本、null 值的默认显示、格式字符串，以及控件、标题、页脚和项元素的样式。GridView 的内容现在已更改为 BoundField 对象，如以下代码片段所示：

```asp
<asp:GridView ID="GridView1" runat="server" DataSourceID="EntityDataSource2"
    AllowPaging="True" AllowSorting="True" AutoGenerateColumns="False">
    <Columns>
        <asp:CommandField ShowDeleteButton="True" ShowEditButton="True"
            ShowSelectButton="True" />
        <asp:BoundField DataField="ContactName" HeaderText="ContactName"
            ReadOnly="True" />
        <asp:BoundField DataField="CompanyName" HeaderText="CompanyName"
            SortExpression="CompanyName" />
        <asp:BoundField DataField="ContactTitle" HeaderText="ContactTitle"
            SortExpression="ContactTitle" />
        <asp:BoundField DataField="Address" HeaderText="Address"
            SortExpression="Address" />
        <asp:BoundField DataField="City" HeaderText="City"
            SortExpression="City" />
        <asp:BoundField DataField="Region" HeaderText="Region"
            SortExpression="Region" />
        <asp:BoundField DataField="PostalCode" HeaderText="PostalCode"
            SortExpression="PostalCode" />
        <asp:BoundField DataField="Country" HeaderText="Country"
            SortExpression="Country" />
    </Columns>
</asp:GridView>
```

## 将模板与网格一起使用

要进行更多自定义，可以使用模板。使用字段编辑器，可以将列转换为模板。将 Contact 字段更改为模板后，现在使用 TemplateField 而不是 BoundField，如以下代码片段所示。使用模板字段，可以创建不同的用户界面，例如 ItemTemplate、EditItemTemplate、AlternatingItemTemplate、HeaderTemplate、FooterTemplate 等。默认的 ItemTemplate 使用 Label，而 EditItemTemplate 使用 TextBox。对于这两者，Text 属性都绑定到绑定对象的 Contact 属性：

```asp
<asp:TemplateField HeaderText="Contact" SortExpression="Contact">
    <EditItemTemplate>
        <asp:TextBox ID="TextBox2" runat="server"
            Text='<%# Bind("Contact") %>'></asp:TextBox>
    </EditItemTemplate>
    <ItemTemplate>
        <asp:Label ID="Label1" runat="server"
            Text='<%# Bind("Contact") %>'></asp:Label>
    </ItemTemplate>
</asp:TemplateField>
```

使用模板编辑器（参见图 40-21），可以将任何 ASP.NET 控件添加到不同的模板模式中。示例为 MeetingRoom 列添加了模板，并在编辑模式下用 DropDownList 控件替换了 TextBox。使用 DropDownList 控件时，数据源被选择为返回会议室的第一个实体数据源控件。可以使用 DataBindings 编辑器绑定 DropDownList 控件的属性，如图 40-22 所示。

![](img/9fdff676649c44eb6299d9627f96c2c3_1323_0.png)

![](img/9fdff676649c44eb6299d9627f96c2c3_1323_1.png)

### 图 40-21

### 图 40-22

生成的 ASPX 代码现在在 EditItemTemplate 中使用 DropDownList，在 ItemTemplate 中使用 Label：

```asp
<asp:TemplateField HeaderText="MeetingRoom" SortExpression="MeetingRoom">
    <EditItemTemplate>
        <asp:DropDownList ID="DropDownList2" runat="server"
            DataTextField="RoomName" DataValueField="ID"
            Width="164px" Height="16px" SelectedValue='<%# Bind("RoomID") %>' >
        </asp:DropDownList>
    </EditItemTemplate>
    <ItemTemplate>
        <asp:Label ID="Label1" runat="server" Text='<%#
            Eval("MeetingRoom.RoomName") %>'></asp:Label>
    </ItemTemplate>
</asp:TemplateField>
```

图 40-23 显示了在编辑模式下打开的带有 DropDownList 的页面。会议室从第一个数据源检索，而网格本身绑定到第二个数据源。

![](img/9fdff676649c44eb6299d9627f96c2c3_1324_0.png)

### 图 40-23

## 自定义对象上下文创建

使用涵盖多个数据源的网格进行显示和编辑是一项简单的任务。到目前为止，没有向代码隐藏文件添加任何一行代码；一切都只是通过使用现有控件的属性来设置。但是，由于页面中使用了多个 EntityDataSource 控件，每个请求都会创建多个对象上下文实例。可以通过向页面添加事件处理程序 OnContextCreating 和 OnContextDisposing 来轻松调整此行为。在 OnContextCreating 方法中，如果该方法是第一次被调用，则会创建一个新的 RoomReservationEntities 对象上下文。此对象上下文被分配给 EntityDataSourceContextCreatingEventArgs 的 Context 属性。分配此上下文后，EntityDataSource 控件将使用它而不是创建一个新的上下文：

```csharp
using System;
using System.Web.UI.WebControls;

namespace ProCSharpSampleWeb.DataAccess
{
    public partial class ShowReservations : System.Web.UI.Page
    {
        private RoomReservationEntities data;

        protected void Page_Load(object sender, EventArgs e)
        {
        }

        protected void OnContextCreating(object sender,
            EntityDataSourceContextCreatingEventArgs e)
        {
            if (data == null)
            {
                data = new RoomReservationEntities();
            }
            e.Context = data;
        }

        protected void OnContextDisposing(object sender,
            EntityDataSourceContextDisposingEventArgs e)
        {
            if (data != null)
            {
                data.Dispose();
                data = null;
            }
        }
    }
}
```

对于两个 EntityDataSource 对象，ContextCreating 和 ContextDisposing 事件被设置为相应的事件处理程序，性能得到了提高。

> **注意** 使用 EntityDataSource 控件（或许多其他数据源控件）的优势在于可以非常快速地构建 Web 应用程序。但是，其劣势是数据访问代码与 UI 耦合。这对 Web 应用程序的单元测试和可维护性没有帮助。ObjectDataSource 可以解决此问题，将数据访问代码与 UI 分离，如下一节所述。

## 对象数据源

与 EntityDataSource 直接使用 ADO.NET 实体框架不同，ObjectDataSource 可以使用带有静态或实例成员的类并调用这些成员。这为您处理数据访问代码提供了更大的灵活性。

RoomReservationFactory 类实现了 MeetingRooms、GetReservationsByRoom 和 UpdateReservation 方法：

```csharp
using System.Collections.Generic;
using System.Data;
using System.Linq;

namespace ProCSharpSampleWeb.DataAccess
{
    public class RoomReservationFactory
    {
        public IEnumerable<MeetingRoom> MeetingRooms()
        {
            IEnumerable<MeetingRoom> rooms;
            using (RoomReservationEntities data = new RoomReservationEntities())
            {
                rooms = data.MeetingRooms.ToList();
            }
            return rooms;
        }

        public IEnumerable<Reservation> GetReservationsByRoom(int roomId)
        {
            IEnumerable<Reservation> reservations;
            using (RoomReservationEntities data = new RoomReservationEntities())
            {
                reservations = data.Reservations.Where(r => r.RoomId == roomId).ToList();
            }
            return reservations;
        }
    }
}
```

