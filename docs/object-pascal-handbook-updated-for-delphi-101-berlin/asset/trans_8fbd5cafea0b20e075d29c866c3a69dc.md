

## 编译器生成的信息

你无需做任何事情即可让编译器将此额外信息添加到你的可执行程序中（无论其类型：应用程序、库、包等）。只需打开一个项目并编译它。默认情况下，编译器为所有字段（包括私有字段）以及公共和已发布的方法和属性生成扩展 RTTI。你可能会惊讶地发现，你会获得私有字段的 RTTI 信息，但这是动态操作（如二进制对象序列化和堆上对象跟踪）所必需的。

你可以根据一组设置矩阵来控制扩展 RTTI 的生成：一个轴是可见性，另一个轴是成员类型。下表显示了系统默认值：

| | 字段 | 方法 | 属性 |
|---|---|---|---|
| 私有 | x | | |
| 保护 | x | | |
| 公共 | x | x | x |
| 已发布 | x | x | x |

从技术上讲，四个可见性设置通过以下集合类型指示，该类型在 System 单元中声明：

```
type
  TVisibilityClasses = set of (vcPrivate,
    vcProtected, vcPublic, vcPublished);
```

为此集合有一些可直接使用的常量值，指示应用于 TObject 并默认由所有其他类继承的默认 RTTI 可见性设置：

```
const
  DefaultMethodRttiVisibility = [vcPublic, vcPublished];
  DefaultFieldRttiVisibility = [vcPrivate..vcPublished];
  DefaultPropertyRttiVisibility = [vcPublic, vcPublished];
```

编译器生成的信息由一个新指令 $RTTI 控制，该指令具有一个状态，指示设置是针对给定类型还是也针对其后代（EXPLICIT 或 INHERITED），后跟三个说明符以设置方法、字段和属性的可见性。System 单元中应用的默认值为：

```
{$RTTI INHERIT
  METHODS(DefaultMethodRttiVisibility)
  FIELDS(DefaultFieldRttiVisibility)
  PROPERTIES(DefaultPropertyRttiVisibility)}
```

要完全禁用类中所有成员的扩展 RTTI 生成，可以使用以下指令：

```
{$RTTI EXPLICIT METHODS([]) FIELDS([]) PROPERTIES([])}
```

> **注意** 你不能将 RTTI 指令放在单元声明之前，就像其他编译器指令那样，因为它取决于 System 单元中定义的设置。如果这样做，你会收到一条内部错误消息，这并不特别直观。无论如何，只需将其移至单元语句之后即可。

使用此设置时，请考虑它仅应用于你的代码，且无法完全移除，因为 RTL 和其他库类的 RTTI 信息已经编译到相应的 DCU 和包中。还要记住，$RTTI 指令不会对已发布类型生成的传统 RTTI 造成任何变化：无论 $RTTI 指令如何，这仍然会被生成。

> **注意** 可在 System.Rtti 单元中使用的 RTTI 处理类（将在即将到来的章节中介绍）会挂钩到传统 RTTI 及其 PTypeInfo 结构。

你可以使用此指令来停止为自己的类生成扩展 RTTI。在另一端，如果你愿意，也可以增加生成的 RTTI 数量，包括私有和保护的方法及属性（尽管这意义不大）。

将扩展 RTTI 信息添加到可执行文件的明显效果是文件会变大（主要缺点是分发的文件更大，因为额外的加载时间和内存占用并不那么重要）。现在你可以从程序的单元中移除 RTTI，如果你决定不在代码中使用 RTTI，这可能会产生积极影响……RTTI 是一种强大的技术，如你将在本章中看到，在大多数情况下，它值得付出额外的可执行文件大小。

## 弱链接和强链接类型

你还能做什么来减小程序的大小？实际上，你可以做些什么，即使其效果不会很大，但会是显著的。

在评估可执行文件中可用的 RTTI 信息时，请考虑编译器添加的内容，链接器可能会移除。默认情况下，程序中未编译的类和方法不会获得扩展 RTTI（这将相当无用），因为它们也不会获得基本 RTTI。在另一端，如果你希望包含并使所有扩展 RTTI 生效，你需要链接即使你在代码中未显式引用的类和方法。

有两个编译器指令可用于控制链接到可执行文件的信息。第一个（已完全记录）是 $weakLinkRTTI 指令。启用它后，对于程序中未使用的类型，类型本身及其 RTTI 信息都将从最终可执行文件中移除。

或者，你可以使用 $StrongLinkTypes 指令强制包含所有类型及其扩展 RTTI。对许多程序来说，效果很显著，程序大小几乎会增加一倍。

## RTTI 单元

如果为所有类型生成扩展 RTTI 是 Object Pascal 中反射的第一个支柱，那么第二个支柱就是能够以简单高层的方式导航这些信息，这要归功于 System.Rtti 单元。第三个支柱，正如我们稍后将看到的，是对自定义属性的支持。但让我一步步来。

传统上，Object Pascal 应用程序可以（并且仍然可以）使用 System.TypInfo 单元的函数来访问“已发布”的运行时类型信息。该单元定义了多个低级数据结构和函数（全部基于指针和记录），并附带几个高级例程来使事情变得容易一些。

相反，RTTI 单元使得使用扩展 RTTI 变得非常容易，提供了一组带有适当方法和属性的类。要访问各种对象，入口点是 TRttiContext 记录结构，它有四个方法来查找可用类型：

```
function GetType (ATypeInfo: Pointer): TRttiType; overload;
function GetType (AClass: TClass): TRttiType; overload;
function GetTypes: TArray<TRttiType>;
function FindType (const AQualifiedName: string): TRttiType;
```

如你所见，你可以传递一个类、从类型获得的 PTypeInfo 指针、一个限定名称（带有单元名称装饰的类型名称，如“System.TObject”），或者检索完整的类型列表，该列表定义为 RTTI 类型的数组，或者更准确地说是 TArray<TRttiType>。

我正是在下面的清单中使用了最后一个调用，这是 TypesList 应用程序项目中代码的简化版本：

```
procedure TFormTypesList.btnTypesListClick(Sender: TObject);
var
  aContext: TRttiContext;
  theTypes: TArray<TRttiType>;
  aType: TRttiType;
begin
  theTypes := aContext.GetTypes;
  for aType in theTypes do
    if aType is InstanceType then
      Show(aType.QualifiedName);
  end;
```

GetTypes 方法返回完整的数据类型列表，但程序仅筛选表示类的类型。该单元中还有大约十几个其他类表示类型。

> **注意** RTTI 单元将类类型称为“实例”或“实例类型”（如 TRttiInstanceType）。这有点令人困惑，因为我们通常使用实例一词来指代实际对象。

类型列表中的各个对象是继承自 TRttiType 基类的类。具体来说，我们可以查找 TRttiInstanceType 类类型，将上面的代码重写为以下修改后的片段：

```
for aType in theTypes do
  if aType is TRttiInstanceType then
    Show(aType.QualifiedName);
```

演示的实际代码要复杂一些，因为它首先填充一个字符串列表，对元素进行排序，然后填充 ListView 控件，使用 BeginUpdate 和 EndUpdate 进行优化，（并在周围使用 try finally 块以确保始终执行结束操作）：

```
var
  aContext: TRttiContext;
  theTypes: TArray<TRttiType>;
  sList: TStringList;
  aType: TRttiType;
  sTypeName: string;
begin
  ListView1.ClearItems;
  sList := TStringList.Create;
  try
    theTypes := aContext.GetTypes;
    for aType in theTypes do
      if aType is InstanceType then
        sList.Add(aType.QualifiedName);
    sList.Sort;
    ListView1.BeginUpdate;
    try
      for sTypeName in sList do
        (ListView1.Items.Add).Text := sTypeName;
    finally
      ListView1.EndUpdate;
```

