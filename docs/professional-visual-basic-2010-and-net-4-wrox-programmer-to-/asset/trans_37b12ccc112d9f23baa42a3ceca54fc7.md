

除此属性外，每个用户定义类型还需要实现共享方法 `Parse` 和实例方法 `ToString`。这些方法可在您的新数据类型与临时格式 `SqlString` 之间进行转换。最后，您还应在结构中实现 `INullable`，尽管这不是强制要求。此接口要求添加 `IsNull` 属性，该属性使您的用户定义类型能够处理 null 值，无论是存储在数据库中还是从客户端传递。

> 如果您使用 Visual Studio 创建用户定义类型，则最好在开始使用它们之前创建并调试所有用户定义类型，尤其是如果您需要在任何表列中使用它们。这是因为 Visual Basic 在部署项目时会删除 SQL Server 项目中创建的所有对象。如果您有使用任何用户定义类型的表，则将无法删除用户定义类型，因此也无法部署您所做的更改。如果您需要进行更改，可能会收到类似“无法删除类型 'Location'，因为它当前正在使用中。”的错误。此错误会导致项目的部署步骤失败。如果发生这种情况，请更改列类型或暂时删除表。然后根据需要重新部署用户定义类型。不要忘记将列改回，或重新创建表。

虽然您可以使用任何 DLL 编写与 SQL Server 集成的代码，但 Visual Studio 提供了 Visual Basic SQL CLR 数据库项目（参见图 12-19）。此项目类型生成 DLL，同时也将 DLL 连接到数据库。

![](img/855329d412afe94041d9d66af91073f1_516_0.png)

图 12-19

> 仅当您已安装 Service Pack 1 的累积更新 5 时，SQL Server 2008 才支持 .NET 4 程序集。

创建新 SQL Server 项目时，Visual Studio 会提示您确定将托管 DLL 的数据库。此时，您可以选择现有数据库连接或创建新连接。对于示例项目，请创建名为 FooStore 的新数据库。Visual Studio 还会询问您是否要在连接上启用 SQL/CLR 调试。通常，您会希望在开发服务器上启用此功能，但请记住，调试时服务器仅限于单个连接。创建项目后，您可以通过“项目”菜单添加各种数据库类型。部署项目（通过“生成”菜单上的“部署”选项）将创建的 DLL 加载到数据库中。然后，您可以通过查看服务器资源管理器中的“程序集”文件夹来检查创建的对象（参见图 12-20）。

以下代码示例展示了用 Visual Basic 编写的简单 Location 用户定义类型。此类型用于标识地理位置。我们将在本章余下部分使用它来跟踪客户和商店的位置。Location 类型具有两个主要属性：Latitude 和 Longitude。通过从“项目”菜单中选择“添加用户定义类型”来创建此文件。

```
Imports System
Imports System.Data
Imports System.Data.SqlClient
Imports System.Data.SqlTypes
Imports Microsoft.SqlServer.Server

<Serializable()> _
<Microsoft.SqlServer.Server.SqlUserDefinedType(Format.Native)> _
Public Structure Location
    Implements INullable
    Public ReadOnly Property IsNull() As Boolean Implements INullable.IsNull
        Get
            If Me.Latitude = Double.NaN OrElse Me.Longitude = Double.NaN Then
                _isNull = True
            Else
                _isNull = False
            End If
            Return _isNull
        End Get
    End Property
    Public Shared ReadOnly Property Null As Location
        Get
            Dim result As Location = New Location
            result._isNull = True
            result.Latitude = Double.NaN
            result.Longitude = Double.NaN
            Return result
        End Get
    End Property
    Public Overrides Function ToString() As String
        Return String.Format("{0}, {1}", Latitude, Longitude)
    End Function
    Public Shared Function Parse(ByVal s As SqlString) As Location
        If s.IsNull Then
            Return Null
        End If
        Dim result As Location = New Location
        Dim temp() As String = s.Value.Split(CChar(","))
        If temp.Length > 1 Then
            result.Latitude = Double.Parse(temp(0))
            result.Longitude = Double.Parse(temp(1))
        End If
        Return result
    End Function
```

![](img/855329d412afe94041d9d66af91073f1_517_0.png)

图 12-20

```
Public Function Distance(ByVal loc As Location) As Double
    Dim result As Double
    Dim deltaLat As Double
    Dim deltaLatRad As Double
    Dim deltaLong As Double
    Const EARTH_RADIUS As Integer = 6378 'kilometers
    Dim lat1 As Double
    Dim lat1Rad As Double
    Dim long1 As Double
    Dim long2 As Double
    ' convert to radians
    lat1 = Me.Latitude * Math.PI / 180
    lat2 = loc.Latitude * Math.PI / 180
    long2 = loc.Longitude * Math.PI / 180
    formula = http://mathforum.org/library/drmath/view/51711.html
    deltaLat = lat2 - lat1
    temp = (Math.Sin(deltaLat / 2)) ^ 2 + _
        Math.Cos(lat1) * Math.Cos(lat2) * _
        (Math.Sin(deltaLong / 2)) ^ 2
    temp = 2 * Math.Atan2(Math.Sqrt(temp), Math.Sqrt(1 - temp))
    Return EARTH_RADIUS * temp
End Function

Private _lat As Double
Private _long As Double
Private _isNull As Boolean
Public Property Latitude() As Double
    Get
        Return _lat
    End Get
    Set(ByVal value As Double)
        _lat = value
    End Set
End Property

Public Property Longitude() As Double
    Get
        Return _long
    End Get
    Set(ByVal value As Double)
        _long = value
    End Set
End Property
End Structure
```

来自 FooStore 的代码片段

除了 Latitude 和 Longitude 属性外，Location 类型还定义了 Distance 方法。此方法用于确定两个位置之间的距离。它使用计算球面上两点之间距离的公式来计算距离。该公式在“Ask Dr. Math”论坛中有明确描述（参见 http://mathforum.org/library/drmath/view/51879.html）。由于地球不是完美的球体，此计算仅为估算，但对于我们的需求来说应足够准确。

查看项目的属性；在属性的“数据库”选项卡上，确保连接字符串已设置为 FooStore 数据库。暂时将权限级别选择为 Safe。在解决方案资源管理器中右键单击项目并选择“部署”；这将生成项目并将 DLL 复制到数据库。

既然您已创建 Location 类型，即可在表定义中使用它。此处我们将创建电子商务应用程序的一部分，以演示 Location 和其他 SQL Server 功能的用法。

假设您正在为同时拥有实体店铺的在线商店创建应用程序。当客户下订单购买产品时，您显然需要从某个位置发货。主要的在线卖家通常拥有可用于履行这些订单的大型仓库。然而，他们通常仅限于从这些仓库发货。其他公司拥有储备了许多可订购商品的实体店。如果其中一家店铺有库存且离客户更近，那么使用店铺中的库存来履行来自网站的订单，难道不是合理的吗？这将节省运费，并能更快地将产品送到客户手中。这将为您节省资金，并带来更满意的客户，他们更有可能再次从您处订购。这种假设场景在一天中可能会多次用到，因此，将其移至存储过程有助于提高性能。如果需要，确定使用哪家店铺所需的计算也可以对其进行优化。

使用 SQL Server Management Studio 或 Visual Studio 中的服务器资源管理器打开数据库。创建名为 stores 的表。此表将用于跟踪实体店铺位置。图 12-21 显示了表的布局。请注意，新的位置数据类型应出现在数据类型列表中；它不是按字母顺序插入的。

![](img/855329d412afe94041d9d66af91073f1_519_0.png)

图 12-21

id 列定义为标识列，且是主键。暂时不要往表中添加任何数据，除非您知道每个位置的适当纬度和经度。我们稍后将创建一个用于计算位置的函数。

除了 Stores 表外，还需创建两个表：一个用于产品（参见图 12-22），另一个用于跟踪本章中可用的库存（参见图 12-23）。

![](img/855329d412afe94041d9d66af91073f1_519_1.png)

![](img/855329d412afe94041d9d66af91073f1_519_2.png)

图 12-22

图 12-23

与 Stores 表一样，Products 表的 id 列是标识字段。Name 字段将包含产品名称，Price 反映每个商品的单价。典型的产品表可能还有其他列；此表已尽可能保持简单，仅用于本示例。

Stock 表将提供 Stores 表和 Products 表之间的连接。它使用两个主键的组合作为其键（请参阅图 12-23）。这意味着每个商店和产品的组合只有一个条目，包含每个商店的产品数量。

示例的表已就绪，我们将把注意力转向使用用 Visual Basic 编写的 SQL Server 函数来确定位置的方法。

## 创建函数

函数是 SQL Server 的一项功能，可用于执行返回标量值或值表的简单计算。这些函数与存储过程不同，通常用于执行某些计算或操作，而非专门作用于表。您可以使用 T-SQL 或 Visual Basic 创建函数。

使用 Visual Basic 创建函数时，您需要定义一个包含一个或多个方法的类。您希望作为 SQL Server 函数提供的方法应使用 Microsoft.SqlServer.Server.SqlFunctionAttribute 特性进行标记。SQL Server 将注册这些方法，之后即可在数据库中使用它们。SqlFunction 特性接受多个可选参数，如表 12-4 所示。

