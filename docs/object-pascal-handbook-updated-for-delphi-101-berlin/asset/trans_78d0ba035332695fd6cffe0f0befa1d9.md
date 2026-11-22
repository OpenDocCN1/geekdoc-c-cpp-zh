
## 使用 TObject 虚方法

这是一个基于部分 TObject 虚方法的示例。该示例中的类重写了其中两个方法：

```
type
  TAnyObject = class
    private
      Value: Integer;
      name: string;
    public
      constructor Create (aName: string; aValue: Integer);
      function Equals(obj: TObject): Boolean; override;
      function ToString: string; override;
  end;
```

在三个方法的实现中，我只需将对 GetType 的调用更改为 ClassType：

```
constructor TAnyObject.Create(aName: string;
  aValue: Integer);
begin
  inherited Create;
  name := aName;
  Value := aValue;
end;

function TAnyObject.Equals(obj: TObject): Boolean;
begin
  Result := (obj.ClassType = Self.ClassType) and
    ((obj as TAnyObject).Value = Self.Value);
end;

function TAnyObject.ToString: string;
begin
  Result := Name;
end;
```

请注意，如果对象属于完全相同的类且值匹配，则视为相等，而其字符串表示仅包含 name 字段。程序在启动时会创建此类的一些对象：

```
procedure TFormSystemObject.FormCreate(Sender: TObject);
begin
  a01 := TAnyObject.Create ('a01', 10);
  a02 := TAnyObject.Create ('a02 or a03', 20);
  a03 := a02;
  a04 := TAnyObject.Create ('a04', 20);
  ...
```

请注意，两个引用（a02 和 a03）指向内存中的同一个对象，且最后一个对象（a04）具有相同的数值。程序有一个用户界面，允许用户选择任意两个项目，并使用 Equals 以及直接引用比较来比较所选对象。

以下是部分结果：

```
Comparing a01 and a04
Equals: False
Reference = False

Comparing a02 and a03
Equals: True
Reference = True

Comparing a03 and a04
Equals: True
Reference = False
```

程序还有另一个按钮，用于对按钮本身测试其中一些方法：

```
var
  btn2: TButton;
begin
  btn2 := btnTest;
  Log ('Equals: ' +
    BoolToStr (btnTest.Equals (btn2), True));
  Log ('Reference = ' +
    BoolToStr (btnTest = btn2, True));
  Log ('GetHashCode: ' +
    IntToStr (btnTest.GetHashCode));
  Log ('ToString: ' + btnTest.ToString);
end;
```

输出如下（哈希值在每次执行时会变化）：

```
Equals = True
Reference = True
GetHashCode: 28253904
ToString: TButton
```

## TObject 类摘要

作为总结，这是编译器最新版本中 TObject 类的完整接口（省略了大部分 IFDEF 和低级重载，以及私有和受保护部分）：

```
type
  TObject = class
  public
    constructor Create;
    procedure Free;
    procedure DisposeOf;
    class function InitInstance(Instance: Pointer): TObject;
    procedure CleanupInstance;
    function ClassType: TClass; inline;
    class function ClassName: string;
    class function ClassNameIs(const Name: string): Boolean;
    class function ClassParent: TClass;
    class function ClassInfo: Pointer; inline;
    class function ClassInstanceSize: Integer; inline;
    class function InheritsFrom(Ancestor: TClass): Boolean;
    class function MethodAddress(const Name: string): Pointer;
    class function MethodName(Address: Pointer): string;
    function QualifiedClassName: string;
    function FieldAddress(const Name: string): Pointer;
    function GetInterface(const IID: TGUID; out Obj): Boolean;
    class function GetInterfaceEntry(const IID: TGUID): PInterfaceEntry;
    class function GetInterfaceTable: PInterfaceTable;
    class function UnitName: string;
    class function UnitScope: string;
    {$IFDEF AUTOREFCOUNT}
    function _ObjAddRef: Integer; virtual;
    function _ObjRelease: Integer; virtual;
    {$ENDIF}
    function Equals(Obj: TObject): Boolean; virtual;
    function GetHashCode: Integer; virtual;
    function ToString: string; virtual;
    function SafeCallException(ExceptObject: TObject; ExceptAddr: Pointer): HResult; virtual;
    procedure AfterConstruction; virtual;
    procedure BeforeDestruction; virtual;
    procedure Dispatch(var Message); virtual;
    procedure DefaultHandler(var Message); virtual;
    class function NewInstance: TObject; virtual;
    procedure FreeInstance; virtual;
    destructor Destroy; virtual;
    public
    property RefCount: Integer read FRefCount;
    property Disposed: Boolean read GetDisposed;
  end;
```

## Unicode 与类名

像 MethodAddress 和 FieldAddress 这样的重载方法可以接受 UnicodeString（通常为 UTF-16）或 ShortString 参数（后者被视为 UTF-8 字符串）。事实上，接受普通 Unicode 字符串的版本会通过调用函数 UTF8EncodeToShortString 将其转换：

```
function TObject.FieldAddress(const Name: string): Pointer;
begin
  Result := FieldAddress(UTF8EncodeToShortString(Name));
end;
```

自语言引入 Unicode 支持以来，Object Pascal 中的类名在内部使用 ShortString 表示（一个字节字符的数组），但采用 UTF-8 编码，而非 ShortString 类型的传统 ANSI 编码。这种情况既发生在 TObject 层级，也发生在 RTTI 层级。

例如，ClassName 方法的实现方式为（使用了一些非常丑陋的低级代码）：

```
class function TObject.ClassName: string;
begin
  Result := UTF8ToString (
    PShortString (PPointer (
    Integer(Self) + vmtClassName)^)^);
end;
```

同样，在 TypInfo 单元中，所有访问类名的函数都会将内部的 UTF-8 ShortString 表示转换为 UnicodeString。属性名称也会发生类似情况。

## System 单元

虽然 TObject 类在语言中显然起着根本作用，以至于很难说它是语言的一部分还是运行时库的一部分，但 System 单元中还有其他低级类，它们构成了编译器支持的基本且集成的部分。不过，该单元的大部分内容由低级数据结构、简单记录结构、函数和过程以及少数几个类组成。

这里我将主要关注类，但不可否认的是，System 单元中的许多其他功能对语言至关重要。例如，系统单元定义了所谓的“内置”函数，这些函数没有实际代码，而是由编译器直接解析。sizeof 就是一个示例，编译器会直接将其替换为作为参数传递的数据结构的实际大小。

通过阅读添加到 System 单元开头的注释，可以了解其特殊作用（这主要是为了解释为什么浏览系统符号会导致进入此单元……但不是你要找的那个符号）：

> { 预定义的常量、类型、过程、 }
> { 和函数（例如 True、Integer 或 }
> { writeln）没有实际声明。}
> { 相反，它们内置于编译器中。}
> { 并被视为在 System 单元开头声明。}

阅读该单元的源代码可能相当乏味，也正因为如此，这里可以找到整个运行时库的一些低级代码。因此，我决定只描述其内容中非常有限的部分。

## 选定的 System 类型

如上所述，System 单元定义了核心数据类型以及针对不同数值类型、其他序数类型和字符串的许多类型别名。还有其他由系统在低级别使用的核心数据类型（包括枚举、记录和强类型别名），值得一看：

- TVisibilityClasses 是一个用于 RTTI 可见性设置的枚举（有关更多详细信息，请参见第 16 章）
- TGUID 是一个用于表示 Windows 上 GUID 的记录，但也适用于所有其他受支持的操作系统
- TMethod 是一个核心记录，表示用于事件处理程序的结构，包含一个指向方法地址的指针和一个指向当前对象的指针（在第 10 章中简要提及）
- TMonitor 是一个实现线程同步机制（称为“监视器”）的记录，该机制由 C.A.R. Hoare 和 Per Brinch Hansen 发明，并在 Wikipedia 的“监视器同步”条目下详细介绍。这是语言本身的核心线程支持功能，因为 TMonitor 信息附加到系统中的任何对象。
- TDateTime 是 Double 类型的强类型别名，用于存储日期信息（在值的整数部分）和时间信息（在值的小数部分）。其他别名包括 TDate 和 TTime 类型。这些类型在第 2 章中介绍。
- THandle 是数值类型的别名，用于表示对操作系统对象的引用，通常称为“句柄”（至少在 Windows API 术语中）。
- TMemoryManagerEx 是一个记录，保存核心内存操作，允许用自定义内存管理器替换系统内存管理器（这是 TMemoryManager 的较新版本，仍可用于向后兼容）。
- THeapStatus 是一个包含堆内存状态信息的记录，在第 13 章中简要提及。
