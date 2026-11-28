

```csharp
Dictionary<string, Color> namedColors = new Dictionary<string, Color>
{
    ["red"] = new Color(1.0, 0.0, 0.0),
    ["orange"] = new Color(1.0, 0.64, 0.0),
    ["yellow"] = new Color(1.0, 1.0, 0.0),
};
```

## 自定义转换

在 C# 中，您可以在没有直接继承关系的类型之间进行强制转换。例如：

```
int a = (int)3.0; // Explicit cast or conversion from a double to an int.
double b = 3; // Implicit cast or conversion from an int to a double.
```

您可以为自己创建的类型定义自定义转换。自定义转换的操作方式很类似于运算符重载，但有一些区别。为了说明，让我们将之前的 Point 类重命名为 Point2，并且假设我们还有一个带有 X、Y 和 Z 属性的 Point3，用于表示 3D 位置。

```
public record Point2(double X, double Y);
public record Point3(double X, double Y, double Z);
```

在这两种类型之间进行转换可能很有用。您甚至可以将 Point2 视为 Z 坐标为 0 的 Point3。

我们必须考虑这种转换中可能会丢失什么数据。从 Point2 到 Point3 不会丢失任何数据。Point3 可以保留 X 和 Y 值，并使用 0 作为默认的 Z 值。但是，从 Point3 到 Point2 会丢失 Z 分量。从 Point2 到 Point3 的自动转换可能是合理的。从 Point3 到 Point2 的自动转换可能是不合理的。int 和 long 的情况也是如此。从 int 到 long 的强制转换是隐式的，但反向则需要显式声明强制转换：

```
int a = 0;
long b = a; // Implicit cast.
int c = (int)b; // Explicit cast.
```

long 可以准确存储 int 可能持有的每个值，因此转换是安全的。int 不能包含 long 的所有可能值，因此转换有风险且必须显式写出。在为 Point2 和 Point3 定义转换时，我们必须牢记这一点。

这是我们的第一个转换，从 Point2 到 Point3：

```
public static implicit operator Point3(Point2 p) => new Point3(p.X, p.Y, 0);
```

自定义转换很类似于运算符（实际上，它是在定义类型转换运算符）。两个主要区别是 implicit 关键字和名称 Point3。每个运算符要么是 implicit，要么是 explicit。这个选择指示强制转换是否可以自动发生（implicit）还是必须显式写出（explicit）。您在名称所在的位置列出要转换的目标类型。上面的示例是从 Point2（基于参数类型）到 Point3（基于“名称”）的转换。

主体执行转换。与任何方法一样，您可以使用表达式主体或块主体。

自定义转换放入 Point2 或 Point3 中。由于涉及转换的类型，此运算符必须放入 Point2 或 Point3 中。

将此转换添加到 Point2 或 Point3 中后，我们现在可以编写如下代码：

```
Point2 a = new Point2(1, 2);
Point3 b = a;
```

即使两者之间没有继承关系，从 Point2 到 Point3 的转换也会自动发生。编译器会看到转换的需求，查找合适的转换并应用它。

从 Point3 到 Point2 的转换会丢失数据，因此我们将其定义为显式转换：

```
public static explicit operator Point2(Point3 p) => new Point2(p.X, p.Y);
```

我们选择 explicit 而不是 implicit，因为我们不希望有人在没有明确请求的情况下丢失数据。

```
Point3 a = new Point3(1, 2, 3);
Point2 b = (Point2)a;
```

## 自定义转换的陷阱及一些替代方案

自定义转换会创建新对象，这对引用类型可能会产生意外后果。假设我们使 Point3 的属性可设置，并且还创建了此方法：

```
void MoveLeft(Point3 p) => p.X--;
```

考虑以下用法：

```
Point2 point = new Point2(0, 0);
MoveLeft(point);
```

乍看之下，这段代码似乎很合理。point 在调用 MoveLeft 之前会转换为 Point3，然后 point 会被移动。但是，转换为 Point3 会创建一个新对象，传递给 MoveLeft 的正是这个新对象。原始的 Point2 保持不变。

此类错误很难被注意到。有些人建议完全避免自定义转换，因为存在此类微妙问题。何时以及如何使用自定义转换由您决定，但了解替代方案很有用。我们可以改为创建这个简单方法：

```
public Point3 ToPoint3() => new Point3(X, Y, 0);
```

这要求我们调用 ToPoint3()，这更有可能引起警觉：

```
Point2 point = new Point2(0, 0);
MoveLeft(point.ToPoint3());
```

使用这段代码，更明显地表明您正在传递一个独立的对象。

您也可以定义一个执行转换的构造函数：

```
public Point3(Point2 p) : this(p.X, p.Y, 0) { }
```

转换也更加明显：

```
Point2 point = new Point2(0, 0);
MoveLeft(new Point3(point));
```

自定义转换并非邪恶，但在编写它们时请牢记这一后果。

## 知识检查：运算符 25 XP

通过以下问题检查您的知识：

- 1. 判断题。运算符重载允许您定义新运算符，例如 @。
- 2. 判断题。您可以重载所有 C# 运算符。
- 3. 判断题。运算符重载必须是 public 的。

答案：(1) 错误 (2) 错误 (3) 正确。

## 挑战：导航操作数城市 100 XP

操作数城市是一座精心规划的城市，分为城市街区，南北向和东西向排列。街区按城市中的坐标引用，如同我们在对象洞穴中看到的那样。城镇居民在处理城市街区时使用以下三种类型：

```
public record BlockCoordinate(int Row, int Column);
public record BlockOffset(int RowOffset, int ColumnOffset);
public enum Direction { North, East, South, West }
```

BlockCoordinate 指特定街区的位置，BlockOffset 用于街区之间的相对距离，Direction 指定方向。如同我们在对象洞穴中看到的那样，行从城市北端的 0 开始，向南增加；列从城市西端的 0 开始，向东增加。

该城市长期使用这三种类型，但问题是它们彼此不兼容。该城镇是三枚代码勋章的守护者。如果您能使用它们来帮助使生活更易管理，他们会将每枚勋章都给您。请使用上述代码作为构建内容的起点。

作为运算符勋章的交换，他们要求您使将 BlockCoordinate 与 Direction 相加，以及将 BlockCoordinate 与 BlockOffset 相加以获得新的 BlockCoordinate 变得容易。向 BlockCoordinate 添加运算符以实现此功能。

### 目标：

- 使用上述代码作为起点。
- 向 BlockCoordinate 添加一个加法（+）运算符，它接受 BlockCoordinate 和 BlockOffset 作为参数，并生成一个新的 BlockCoordinate，该坐标指的是从原始坐标开始并按偏移量移动后到达的位置。也就是说，如果我们从 (4, 3) 开始，偏移量为 (2, 0)，则应最终到达 (6, 3)。
- 向 BlockCoordinate 添加另一个加法（+）运算符，它接受 BlockCoordinate 和 Direction 作为参数，并生成一个新的 BlockCoordinate，该坐标是指示方向上的一个街区。如果我们从 (4, 3) 开始并向东走，则应最终到达 (4, 4)。
- 编写代码以确保两个运算符都能正确工作。

## 挑战：操作数城市索引 75 XP

作为索引器勋章的交换，城市要求能够按数字索引 `BlockCoordinate`：`Block[0]` 用于街区的行，`Block[1]` 用于街区的列。通过向 `BlockCoordinate` 类添加一个只读索引器来帮助他们完成这项任务。

### 目标：

- 向 `BlockCoordinate` 添加一个只读索引器，以按索引访问项：索引 0 是行，索引 1 是列。
- 回答这个问题：在这种情况下，索引器是否比直接引用 `Row` 和 `Column` 属性提供许多好处？请说明您的想法。

## 挑战：将方向转换为偏移量 50 XP

操作数居民在日常交流中经常同时使用 `Direction` 和 `BlockOffset`：“向北走”或“向西走两个街区，再向南走一个街区。”但是，将方向转换为 `BlockOffset` 会很方便。例如，北方向将变为偏移量 `{-1, 0}`。如果您能在 `BlockOffset` 中添加一个将 `Direction` 转换为 `BlockOffset` 的自定义转换，操作数居民将把他们最后一枚勋章，即转换勋章，授予您。

### 目标：

- 向 `BlockOffset` 添加一个自定义转换，用于从 `Direction` 转换为 `BlockOffset`。
- 回答这个问题：本挑战未说明是将转换设为显式还是隐式。您选择了哪种，为什么？

