

接受任何 LINQ-to-Objects 或 LINQ-to-XML 查询，并在可用时自动利用多个处理器或内核进行执行。

PLINQ 由以下部分组成：

- Task Parallel Library (TPL) — 这是一个任务并行组件。
- Parallel LINQ (PLINQ) — 这是一个构建在 CLR 托管环境之上的并发执行引擎。

以下是典型 PLINQ 查询的示例：

```
var myList = Enumerable.Range(1, 50);
var result = from i in myList.AsParallel() where i <= 10 select i;
foreach (var x in result)
{
    Console.WriteLine(x);
}
```

AsParallel() 扩展方法定义如下：

```
public static class System.Linq.ParallelEnumerable {
    public static IParallelEnumerable<T> AsParallel<T>(
    //this IEnumerable<T> source) {
    //Other Standard Query Operators
}
```

## 实体框架

实体框架是微软提供的一种扩展 ORM，用于减少应用程序中关系模型与对象模型之间的阻抗失配。它通过实体数据模型（EDM）实现这一目标，EDM 是一种扩展的实体关系模型，允许你使用特定于领域的属性，而无需关心数据在底层数据库中实际如何表示和存储。

实体框架被称为扩展 ORM，是因为它在标准 ORM 之上提供了以下附加功能：

- 更改跟踪
- 实体继承

### 实体框架架构

以下是实体框架的架构组件：

- 实体数据模型 (EDM)
- LINQ to Entities
- 实体客户端
- 对象服务
- 实体 SQL

### 实体数据模型

EDM 是实体框架中的实体关系模型，包含以下三个层：

- 概念层或 C-Space 层 — 使用概念架构定义语言 (CSDL) 进行建模，用于定义实体及其关系。你可以使用实体 SQL（稍后将讨论）从该层查询数据。
- 概念-存储层或 C-S 映射层 — 使用映射规范语言 (MSL) 进行建模，用于将概念层映射到逻辑层。
- 逻辑层或存储层或 S-Space — 使用存储架构定义语言 (SSDL) 进行建模，用于表示正在使用的底层数据库的存储架构。

因此，EDM 使用 .CSDL、.MSL 或 .SSDL 文件来表示每个层。

你可以使用 Visual Studio 2010 自带的实体数据模型向导创建 EDM。具体步骤如下：

- 1. 在解决方案资源管理器中右键单击项目，然后单击“添加新项”。
- 2. 在显示的模板列表中，选择 ADO.NET 实体数据模型，如图 12-3 所示。单击“添加”。

![](img/82380937858cf194794c233587bd3c1e_615_0.png)

图 12-3：创建新的 ADO.NET 实体数据模型

- 3. 接下来显示实体数据模型向导。选择“从数据库生成”，如图 12-4 所示。单击“下一步”。
- 4. 现在，指定连接属性，如图 12-5 所示。单击“下一步”。

![](img/82380937858cf194794c233587bd3c1e_616_0.png)

图 12-4：实体数据模型向导

![](img/82380937858cf194794c233587bd3c1e_616_1.png)

图 12-5：指定数据库连接属性

- 5. 接下来，选择模型中需要的数据库对象，如图 12-6 所示。单击“完成”。

![](img/82380937858cf194794c233587bd3c1e_616_2.png)

图 12-6：选择数据库对象

然后创建 EDM 并将其保存为扩展名为 .edmx 的文件。

清单 12-1 显示了典型 EDM 在其 XML 视图中的一部分示例。请注意，EDM 示例中已删除所有附加属性。

### 清单 12-1：EDM 的 XML 表示

```
<?xml version="1.0" encoding="utf-8"?>
<edmx:Edmx Version="2.0" xmlns:edmx="http://schemas.microsoft.com/ado/2008/10/edmx">
  <!-- EF Runtime content -->
  <edmx:Runtime>
    <edmx:StorageModels>
      <edmx:Schema Namespace="WroxModel.Store" Alias="Self"
        Provider="System.Data.SqlClient"
        ProviderManifestToken="2008" xmlns:store="http://schemas.microsoft.com/ado/2007/12/edm/EntityStoreSchemaGenerator" xmlns="http://schemas.microsoft.com/ado/2009/02/edm/ssdl">
        <EntityContainer Name="WroxModelStoreContainer">
          <EntitySet Name="Product" EntityType="WroxModel.Store.Product"
            store:Type="Tables" Schema="Production" />
        </EntityContainer>
        <EntityType Name="Product">
          <Key>
            <PropertyRef Name="ProductID" />
          </Key>
          <Property Name="ProductID" Type="int" Nullable="false"
            StoreGeneratedPattern="Identity" />
          <Property Name="ModifiedDate" Type="datetime" Nullable="false" />
        </EntityType>
      </edmx:Schema>
    </edmx:StorageModels>
    <edmx:ConceptualModels>
      <edmx:Schema Namespace="WroxModel" Alias="Self"
        xmlns:annotation="http://schemas.microsoft.com/ado/2009/02/edm/annotation"
        xmlns="http://schemas.microsoft.com/ado/2008/09/edm">
        <EntityContainer Name="WroxEntities" annotation:LazyLoadingEnabled="true">
          <EntitySet Name="Products" EntityType="WroxModel.Product" />
        </EntityContainer>
        <EntityType Name="Product">
          <Key>
            <PropertyRef Name="ProductID" />
          </Key>
          <Property Name="ProductID" Type="Int32" Nullable="false"
            annotation:StoreGeneratedPattern="Identity" />
        </EntityType>
      </edmx:Schema>
    </edmx:ConceptualModels>
    <!-- C-S mapping content -->
    <edmx:Mappings>
<Mapping Space="C-S" xmlns="http://schemas.microsoft.com/ado/2008/09/mapping/cs">
<EntityContainerMapping StorageEntityContainer="WroxModelStoreContainer"
CdmEntityContainer="WroxEntities">
<EntitySetMapping Name="Products"><EntityTypeMapping TypeName="IsTypeOf WroxModel.Product">MappingFragment StoreEntitySet="Product">
<ScalarProperty Name="ProductID" ColumnName="ProductID" />
</MappingFragment>
</EntityTypeMapping></EntitySetMapping>
</EntityContainerMapping>
</Mapping>
<!-- EDM Runtime content (DO NOT EDIT MANUALLY BELOW HERE) -->
<Designer xmlns="http://schemas.microsoft.com/ado/2008/10/edmx">
<DesignerInfoPropertySet>
<DesignerProperty Name="MetadataArtifactProcessing" Value="EmbedInOutputAssembly" />
</DesignerInfoPropertySet>
<Connection>
<DesignerInfoPropertySet>
<DesignerProperty Name="ValidateOnBuild" Value="true" />
<DesignerProperty Name="EnablePluralization" Value="True" />
<DesignerProperty Name="IncludeForeignKeysInModel" Value="True" />
</DesignerInfoPropertySet>
</Options>
</Designer>
<Diagrams>
<Diagram Name="WroxModel" ZoomLevel="73">
<EntityTypeShape EntityType="WroxModel.Product" Width="2.625" PointX="0.75" PointY="0.75" Height="5.0436002604166656" IsExpanded="true" />
</Diagram>
</Diagrams>
</edmx:Edmx>
```

### LINQ to Entities

LINQ to Entities 是 LINQ 的一种实现，是一个 API，可用于以强类型方式查询 EDM 公开的数据。

以下代码片段是 LINQ to Entities 查询的示例：

```
WroxModel.WroxEntities context = new WroxModel.WroxEntities();
var result = from product in context.Products
             select product;
foreach (var p in result)
Console.WriteLine (p.ProductName);
```

如本示例所示，创建 EDM 后，查询实体的过程与其他类型的 LINQ 查询完全相同。

### 实体客户端

实体客户端是一个提供程序，充当实体框架中实体级查询的网关。你可以使用此提供程序使用实体 SQL 编写查询，并对 EDM 公开的数据执行 CRUD（创建、读取、更新、删除）操作。

### 实体 SQL

与 T-SQL 类似，实体 SQL 是一种与数据存储无关的基于文本的查询语言，可用于对 EDM 公开的数据执行 CRUD 操作。它不像 LINQ 那样是强类型的，但你可以使用它来组合或构建自己的动态查询，然后执行它们。

以下代码片段说明了如何在应用程序中使用实体 SQL：

```csharp
using (EntityConnection entityConnection =
    new EntityConnection("Name=WroxEntities"))
{
    try
    {
        entityConnection.Open();
        EntityCommand entityCommand = entityConnection.CreateCommand();
        entityCommand.CommandText = "WroxEntities.AddNewProduct";
        entityCommand.CommandType = CommandType.StoredProcedure;
        entityCommand.Parameters.AddWithValue("ProductID", 2);
        entityCommand.Parameters.AddWithValue("ProductName", "DELL");
        entityCommand.Parameters.AddWithValue("ProductType", "Laptop");
        entityCommand.Parameters.AddWithValue("Quantity", 150);
        entityCommand.ExecuteNonQuery();
    }
    catch (Exception ex)
    {
        Console.WriteLine("Error: " + ex.ToString());
    }
}
```

### 对象服务

对象服务是一个 API，允许你将 EDM 公开的实体作为内存对象或内存对象集合进行处理。你可以使用此 API 从任何数据源查询数据。此外，对象服务层提供以下功能：

- 更改跟踪和标识解析
- 惰性加载
- 继承
- 乐观并发

你还可以使用对象服务 API 使用实体 SQL 或 LINQ to Entities 查询 EDM 公开的数据。

