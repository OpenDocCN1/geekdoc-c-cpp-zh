

![](img/2f7f6d57daf7bad0a388e880ce82d059_378_0.png)

## 地址簿应用程序 1.0 版

### 测试用例文档

- 文档历史记录 ........................ 2
- 未决问题 ...................... 2
- 测试计划 .............................. 2
- 添加名称为空的新地址 .... 2
- 添加地址为空的新地址 . 3
- 更新地址 .......................... 3
- 取消地址 .......................... 3
- 删除现有地址数据 ............ 4

图 19.28：测试用例文档快照

当您运行应用程序时可能会出现以下错误。这是因为连接字符串未指向 MDB 文件所在的正确路径。

![](img/2f7f6d57daf7bad0a388e880ce82d059_378_1.png)

图 19.29：运行地址簿应用程序时出错

因此，请单击“Debug”文件夹中存在的配置文件“WindowsAddressBook.exe.config”，并在记事本中打开它。

![](img/2f7f6d57daf7bad0a388e880ce82d059_379_0.png)

图 19.30：编辑“WindowsAddressBook.exe.config”

在记事本中编辑配置文件后，将“ConnectionString”中的“DataSource”属性更改为数据库文件 .MDB 所在的路径。

## 20 自测

### Q1. “Crushader”公司想要改造其网站。“Crushader”希望的重要变更之一是显示广告横幅。作为开发人员，您希望在第一个用户访问应用程序时初始化横幅图片路径。那么您会怎么做？

- 1. 在 global.asax 文件的 application_onstart 事件中添加代码。
- 2. 在 global.asax 文件的 application_begin_request 事件中添加代码。
- 3. 在 global.asax 的 session_onstart 事件中添加代码。
- 4. 在应用程序启动页面的 page_load 事件处理程序中添加代码。
- 5. 创建名为“Banner.ascx”的用户控件，并在该 ascx 中初始化所有图片路径。然后将此 banner.ascx 包含在应用程序中所有需要显示横幅的页面中。

答案 1。

### Q2. 以下哪项是 XML 序列化的局限性？

- A. 在实现 IEnumerable 的类中，集合不会被序列化。
- B. 不能序列化对象的公共字段。
- C. 不能序列化 DataSet 对象。
- D. 不能序列化 XmlNode 对象。
- E. 它不序列化类型信息。

答案 E

XML 序列化不包含类型信息。例如，如果您有一个存在于 Library 命名空间中的 Customer 对象，无法保证它会被反序列化为同一类型的对象。

### Q3. 当将结构体类型强制转换为其实现的接口时，会发生以下哪种情况？

- A. 原始值类型变量被销毁。
- B. 发生可捕获的 InvalidCastException 运行时错误。
- C. 发生编译器错误；结构体类型不能实现接口。
- D. 结构体类型被装箱并创建新的引用类型。
- E. 原始值类型使用 ValueType 类的 ICloneable 实现进行克隆。

D。但是，是的，您可以在结构体中实现接口。由于接口只能是引用类型，因此会被装箱。

```
internal class Piston {}
internal class Engine
{
    private Piston[] myPistons = new Piston[4];
    public bool Ignition()
    {
        //some code
    }
}
public class Car
{
    private Engine myEngine = new Engine();
    public void Start()
    {
        //put in keys etc..
        if (myEngine.Ignition())
        {
            //some more code
        }
    }
}
```

上述示例代码演示了什么概念？

- A. 委托
- B. 组合
- C. 多态
- D. 组合
- E. 继承

答案 B

作为开发人员，您正在显示来自 SQL Server 的产品数据。产品表包含 Productid 和 ProductName。您编写 ADO.NET 代码，使用 SqlDataAdapter 对象和 SqlCommand 对象通过调用存储过程从数据库中检索产品数据。您将 SqlCommand 对象的 CommandType 属性设置为 CommandType.StoredProcedure。您将该对象的 CommandText 属性设置为 procProductList。您的代码成功填充了一个 DataTable 对象，其中包含按 ProductID 降序排列的产品列表。您希望数据按 ProductName 逆字母顺序显示。您应该怎么做？

- A. 将命令文本设置为 "SELECT * FROM procProductList ORDER BY ProductName DESC;"，然后将 DataGrid 控件绑定到 DataTable 对象。
- B. 基于 DataTable 对象创建一个新的 DataView 对象。
- C. 将 DataView 对象的 Sort 属性设置为 "ProductName DESC"。
- D. 将 DataGrid 控件绑定到 DataView 对象。
- E. 将 DataGrid 控件的 AllowSorting 属性设置为 True。
- F. 将显示 ProductName 的 DataGridColumn 的 SortExpression 属性设置为将 DataGrid 控件绑定到 DataTable 对象。
- G. 将 DataTable 对象的 DisplayExpression 属性设置为 "ORDER BY ProductName DESC"。将 DataGrid 控件绑定到 DataTable 对象。

答案 A

### Q6. 在 ASP.NET 中，连接字符串的最快方法是什么？您应该怎么做？

- A. 编写使用 StringBuilder 对象的 Append 方法的代码。
- B. 编写使用 String 对象的 Substring 方法的代码。
- C. 编写使用 String 对象的 Concat 方法的代码。
- D. 编写使用加号（+）运算符连接字符串的代码。

答案：A

### Q7. "Virtual Software public limited"想要使用 ASP.NET 连接到 SQL Server 6.5？

- A. 使用 SqlConnection 对象连接到数据库，并使用 SqlCommand 对象运行返回数据的存储过程。
- B. 使用 OleDbConnection 对象连接到数据库，并使用 OleDbCommand 对象运行返回数据的存储过程。
- C. 配置 SQL Server 以支持 HTTP 访问，并创建 XML 模板以运行以 XML 格式返回数据的存储过程。
- D. 使用 COM interop 创建 ADODB.Connection 对象，并使用 ADODB.Command 对象运行返回数据的 SQL 语句。

答案：B

您不能将 SQL Server .NET 数据提供程序用于 SQL Server 6.5。它仅适用于 SQL 7.0 及更高版本。

### Q8. 您只想获取数据集中更改的数据，以下哪种方法是最佳方式？

- A. productInfo.GetChanges(DataRowState.Detached);
- B. productChanges = productInfo.GetChanges(0);
- C. productChanges.Merge(productInfo, true);
- D. productChanges.Merge(productInfo, false);

答案：B

### Q9. 以下哪项实际执行 .NET 代码？

- A. MSIL       B. CLS
- C. CLR        D. C#
- E. CTS

答案：C

### Q10. 在 OOP 中，隐藏实现并公开接口称为：

- A. 多态
- B. 封装
- C. 重载
- D. 静态

答案：B

### Q11. 垃圾回收器何时运行？

- 1. 应用程序运行超过 30 分钟时。
- 2. 每 1/4 毫秒。
- 3. 应用程序内存不足时。
- 4. 非常随机，从 CPU 时钟中获取随机时间。

答案：3

### Q12. 以下代码中哪一行无效？

```
1. interface Test2
2. {
3. . . int i;
4. void Method2A(int);
5. string Method2B ();
6. }
```

- A. 第 3 行
- B. 第 4 行
- C. 第 5 行

答案：A

### Q13. 您想要调试基于 Web 的 ASP.NET 应用程序。但由于某种原因，未显示调试信息。可能缺少什么？

- A. <%@ Page Debug="true" %>
- B. <%@ Application Debug="true" %>
- C. <%@ Page Trace="true" %>
- D. <%@ Application Trace="true" %>

答案：A。

### Q14. 调用 update 方法后，用于在 DataTable 上指示冲突的属性是什么？

- A. HasErrorConflict
- B. HasError
- C. HasCollision
- D. HasDataError

答案：A

### Q15. 什么是 DiffGram？

- A. 包含数据原始值和当前值的 XML 文件。
- B. 包含原始数据和当前数据之间差异的 XML 文件。
- C. 加载了两个 XML 文件的 DataSet，导致差异为当前值。
- D. 加载了 XML 文件和数据源原始值的 DataSet。

答案：A

### 哪个 ASP.NET 对象封装了客户端和浏览器的状态？

- A. Application 对象
- B. Session 对象
- C. Response 对象。
- D. Request 对象。
- E. Server 对象

答案：B

### Q16. 必须对 Application 对象使用哪种方法，以确保同一时间只有一个进程访问变量？

- A. Synchronize()
- B. Lock() 和 UnLock()
- C. ThreadLock
- D. Synchronize.

答案：B

### Q17. 哪个对象可以帮助您在用户之间维护数据？

- A. Session 对象。
- B. Application 对象。
- C. Response 对象。
- D. Request 对象。
- E. Server 对象

答案：B

### Q18. 在使用 Web 服务之前必须做什么？

- A. 使用 TlbImp.exe 实用程序生成代理库。
- B. 使用 Disco.exe 实用程序生成代理库。
- C. 使用 csc.exe 实用程序生成代理库。
- D. 使用 wsdl.exe 实用程序生成代理库

答案：D

### Q19. 用于验证两个字段是否相等的控件是什么？

- A. RequiredFieldValidator

