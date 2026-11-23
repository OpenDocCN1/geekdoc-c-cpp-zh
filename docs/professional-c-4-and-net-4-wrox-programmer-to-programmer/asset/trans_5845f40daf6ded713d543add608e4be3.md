

除了建议使用的另一种大小写方案是驼峰命名法。驼峰命名法类似于帕斯卡命名法，只是名称中第一个单词的首字母不大写：employeeSalary, confirmationDialog, plainTextEncoding。以下是建议使用驼峰命名法的三种情况：

- 对于类型中所有私有成员字段的名称：
  ```csharp
  public int subscriberId;
  ```

  但是，请注意，通常习惯在成员字段名称前加下划线前缀：
  ```csharp
  public int _subscriberId;
  ```

- 对于传递给方法的所有参数的名称：
  ```csharp
  public void RecordSale(string salesmanName, int quantity);
  ```

- 用于区分否则会具有相同名称的项目。常见示例是当属性封装字段时：
  ```csharp
  private string employeeName;
  
  public string EmployeeName
  {
      get
      {
          return employeeName;
      }
  }
  ```

如果你这样做，应该始终对私有成员使用驼峰命名法，对公共或受保护成员使用帕斯卡命名法，以便使用你代码的其他类只能看到帕斯卡命名法的名称（参数名称除外）。

你还应注意大小写敏感性。C# 区分大小写，因此 C# 中的名称仅在大小写上不同在语法上是正确的，如之前的示例所示。但是，你应该牢记，你的程序集可能会在某个时候被 Visual Basic .NET 应用程序调用——而 Visual Basic .NET 不区分大小写。因此，如果你确实使用仅在大小写上不同的名称，重要的是仅在两个名称都永远不会在程序集外部出现的情况下才这样做。（之前的示例属于可以接受的情况，因为驼峰命名法用于附加到私有变量的名称。）否则，你可能会阻止用 Visual Basic .NET 编写的其他代码正确使用你的程序集。

## 名称样式

你应该在命名风格上保持一致。例如，如果类中的一个方法名为 ShowConfirmationDialog()，那么你不应该给另一个方法命名为 ShowDialogWarning() 或 WarningDialogShow()。另一个方法应该命名为 ShowWarningDialog()。

## 命名空间名称

命名空间名称在设计时尤为重要，需要仔细设计以避免你的命名空间与他人命名空间同名的风险。请记住，命名空间名称是 .NET 区分共享程序集中对象名称的唯一方式。因此，如果你为软件包使用与另一个包相同的命名空间名称，并且两个包都安装在同一台计算机上，就会出现问题。因此，几乎总是个好主意，即使用你的公司名称创建顶级命名空间，然后嵌套后续命名空间来缩小你正在工作的技术、组或部门范围，或者你的类所针对的包的名称。

Microsoft 建议命名空间名称以 <CompanyName>.<TechnologyName> 开头，如以下两个示例：

- ExamplesOfDestructionCorp.RayGunControllers
- WeaponOfDestructionCorp.Viruses

## 名称和关键字

确保名称不与任何关键字冲突非常重要。事实上，如果你尝试用恰好是 C# 关键字的单词来命名代码中的某个项目，你几乎肯定会收到语法错误，因为编译器会假设该名称引用的是一条语句。但是，由于你的类可能会被其他语言编写的代码访问，因此你也不应使用其他 .NET 语言中的关键字作为名称，这一点也很重要。一般来说，C++ 关键字与 C# 关键字相似，因此与 C++ 混淆的可能性不大，而那些仅 Visual C++ 特有的常见关键字通常以两个下划线字符开头。与 C++ 类似，C# 关键字全部小写，因此如果你遵循使用帕斯卡样式名称命名公共类和成员的约定，它们的名称中始终至少包含一个大写字母，就不会有与 C++ 关键字冲突的风险。但是，你更可能遇到 Visual Basic .NET 的问题，因为它的关键字比 C# 多得多，且不区分大小写，这意味着你不能依赖帕斯卡样式名称来命名你的类和方法。

下表列出了 Visual Basic .NET 中的关键字和标准函数调用，如果可能，你应避免为公共 C# 类使用这些关键字（无论大小写组合如何）。

| Abs | Do | Loc | RGB |
| --- | --- | --- | --- |
| Add | Double | Local | Right |
| AddHandler | Each | Lock | RmDir |
| AddressOf | Else | LOF | Rnd |
| Alias | ElseIf | Log | RTrim |
| And | Empty | Long | SaveSettings |
| Ansi | End | Loop | Second |
| AppActivate | Enum | LTrim | Seek |
| Append | EOF | Me | Select |
| As | Erase | Mid | SetAttr |
| Asc | Err | Minute | SetException |
| Assembly | Error | MIRR | Shared |
| Atan | Event | MkDir | Shell |
| Auto | Exit | Module | Short |
| Beep | Exp | Month | Sign |
| Binary | Explicit | MustInherit | Sin |
| BitAnd | ExternalSource | MustOverride | Single |
| BitNot | False | MyBase | Sln |
| BitOr | FileAttr | MyClass | Space |
| BitXor | FileCopy | Namespace | Spc |
| Boolean | FileDateTime | New | Split |
| ByRef | FileLen | Next | Sqrt |
| Byte | Filter | Not | Static |
| ByVal | Finally | Nothing | Step |
| Call | Fix | NotInheritable | Stop |
| Case | For | NotOverridable | Str |
| Catch | Format | Now | StrComp |
| CBool | FreeFile | NPer | StrConv |
| CByte | Friend | NPV | Strict |
| CDate | Function | Null | String |
| CDbl | FV | Object | Structure |
| CDec | Get | Oct | Sub |
| CDir | GetAllSettings | Off | Switch |
| ChDrive | GetAttr | On | SYD |
| Choose | GetException | Open | SyncLock |
| Chr | GetObject | Option | Tab |
| CInt | GetSetting | Optional | Tan |
| Class | GetType | Or | Text |
| Clear | GoTo | Overloads | Then |
| Clng | Handles | Overridable | Throw |
| Close | Hex | Overrides | TimeOfDay |
| Collection | Hour | ParamArray | Timer |
| Command | If | Pmt | TimeSerial |
| Compare | If | Pmt | TimeValue |
| Const | Implements | Preserve | To |
| Const | Imports | Preserve | To |
| Cos | Imports | Print | Today |
| CreateObject | In | Private | Trim |
| CShort | Inherits | Property | Try |
| CSng | Input | Public | TypeName |
| CStr | InStr | Put | TypeOf |
| CurDir | Int | PV | UBound |
| Date | Integer | QBColor | UCase |
| DateAdd | Interface | Raise | Unicode |
| DateDiff | IPmt | RaiseEvent | Unlock |
| DatePart | IRR | Randomize | Until |
| DateSerial | Is | Rate | Val |
| DateValue | IsArray | Read | Weekday |
| Day | IsDate | ReadOnly | While |
| DDB | IsDbNull | ReDim | Width |
| Decimal | IsNumeric | Remove | With |
| Declare | Item | RemoveHandler | WithEvents |
| Default | Kill | Rename | Write |
| Delegate | LCase | Replace | WriteOnly |
| DeleteSetting | Left | Reset | Xor |
| Dim | Lib | Resume | Year |

## 属性和方法的使用

类中可能引起混淆的一个领域是，特定数量是应该用属性还是方法来表示。这里的规则并非一成不变，但一般来说，如果某事物看起来和感觉上应该像变量，你应该使用属性。（如果你不确定什么是属性，请参见第 3 章。）这意味着，其中包括：

- 客户端代码应能读取其值。不推荐使用只写属性，因此，例如，应使用 `SetPassword()` 方法，而不是只写 `Password` 属性。

- 读取值不应花费太长时间。某事物是属性这一事实通常意味着读取它会相对较快。

- 读取值不应有任何可观察且意外的副作用。此外，设置属性的值不应有任何与该属性不直接相关的副作用。设置对话框的宽度会有明显的效果，即更改屏幕上对话框的外观。这没问题，因为这显然与相关属性有关。

- 应该可以按任何顺序设置属性。特别是，在设置属性时，因为另一个相关属性尚未设置而抛出异常不是良好的做法。例如，要使用访问数据库的类，你需要设置 `ConnectionString`、`Username` 和 `Password`，然后调用 `Open` 方法。该类应确保其实现方式允许用户真正按任何顺序设置它们。

- 对属性的连续读取应给出相同的结果。如果属性的值可能会不可预测地变化，你应该将其编码为方法。在监控汽车运动的类中，`Speed` 不是属性的好候选者。此处应使用 `GetSpeed()` 方法；但 `Weight` 和 `EngineSize` 是属性的好候选者，因为对于给定对象它们不会改变。

如果你正在编码的项目满足上述所有标准，它可能是属性的好候选者。否则，你应该使用方法。

## 字段的使用

这里的准则相当简单。字段几乎总是应该是私有的，但在某些情况下，常量或只读字段可以是公共的。原因是，如果你将字段设为公共，可能会妨碍你未来扩展或修改类的能力。

上述准则应为你提供良好实践的表述，你还应将其与良好的面向对象编程风格结合使用。

最后一个值得牢记的有用提示是，Microsoft 在保持一致性方面相当谨慎，并在编写 .NET 基类时遵循了自己的准则。因此，了解编写 .NET 代码时应遵循的约定的一个非常好的方法是直接查看基类——看看类、成员和命名空间是如何命名的，以及类层次结构是如何工作的。基类与你的类之间的一致性将有助于可读性和可维护性。

## 摘要

本章考察了 C# 的一些基本语法，涵盖了编写简单 C# 程序所需的领域。我们涉及了大量内容，但其中大部分对于熟悉任何 C 风格语言（甚至 JavaScript）的开发人员来说都会立即感到熟悉。

你已经看到，虽然 C# 语法与 C++ 和 Java 语法相似，但存在许多细微差别。你还看到，在许多领域，这种语法与用于快速编写代码的设施相结合，例如高质量的字符串处理设施。C# 还有一个强定义的类型系统，基于值类型和引用类型之间的区别。第 3 章和第 4 章涵盖了 C# 的面向对象编程特性。

