

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_476_0.png)

Letters 类在同一文件中添加到 DrawWords 类之后。请确保游戏视口右上角的 Gizmos 按钮已打开；否则，Debug.DrawLines() 函数将无法工作。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_476_1.png)

drawWord 函数写在 DrawWord 类内部。注意大小写的变化，以防止 DrawWord 类与 drawWord 函数发生冲突。Letters 类被分离为 DrawWord 类外部的另一个 public 类。这意味着它可以被另一个类访问；如果你想在自己的项目中使用此功能，请随意使用。

## 7.4.7 我们学到了什么

上述讨论也可作为代码可移植性的一个有趣示例。Letters 类是自包含的，除了用于 Vector3 数据类型的 UnityEngine 之外，不依赖任何其他内容。当你想以不同方式使用同一个函数时，函数重载应该是自然而然的事。这也意味着，如果 someChar 只是一个单个字符对象，你可以简单地调用 drawWord(someChar, 1.0f, new Vector3.zero, Color.red); 来绘制单个字符。

## 7.5 访问器（或属性）

封装是任何类的重要属性。如果你希望在调试时保持理智，保护类免受管理不善至关重要。请考虑以下类：

```
class fluffHead
{
    public int MyNumber;
}
```

public int MyNumber 对任何想要进行更改的人都开放。大部分情况下，这完全没问题。其他对象随时都可以进入并更改 fluffHead 的数字。如果 MyNumber 对 fluffHead 的任何功能都至关重要，那么我们可能会开始遇到问题。为了保护这个数字，你可以添加以下内容：

```
class fluffHead
{
    public readonly int MyNumber;
}
```

此语句将 MyNumber 的读/写能力更改为只读。然而，这样做有若干缺点；最重要的是，doodad 类也不允许更改此变量。如果我们希望在内部保护一个 int，应该将其设为私有，然后提供一个公开可用的版本，其中包含一些检查以阻止我们不想要的值。

```
class fluffHead
{
    //internally stored int
    private int mNumber;
    //publicly accessible interface for int
    public int MyNumber
    {
        get
        {
            return mNumber;
        }
        set
        {
            if (value >= 0)
                mNumber = value;
            else
                mNumber = 0;
        }
    }
    //constructor
    public fluffHead()
    {
        mNumber = 0;
    }
}
void Start ()
{
    fluffHead fh = new fluffHead ();
    fh.MyNumber = -1;//trying to set to a negative value
    Debug.Log (fh.MyNumber);//it didn't work!
}
```

这里我们有一个私有的 mNumber 和一个公开的 MyNumber。我们计划在类内部使用其中一个，而将另一个公开。我们假设这个数字永远不应该为负数。为了防止 mNumber 被错误地设置为负数，我们将在 MyNumber 中添加逻辑以保持数字有效。

### 7.5.1 值

代码中 mNumber = value; 的位置很重要。value 关键字是正在为 MyNumber 赋予某种类型值的那个数。在使用 get{} set{} 表示法时，value 就像一个接球手套，用来接收传入的数据。这涵盖了进入变量的任何值。这可能是一个结构体、一个字符串，或任何东西，只要类型匹配即可。

### 7.5.1.1 基本示例

在其最简单的形式中，get;set; 表示法可以如下简单：

```
class GetSet
{
    public int myInt {get; set;}
}
void Start ()
{
    GetSet gs = new GetSet();
    gs.myInt = 10;
    Debug.Log(gs.myInt);
}
```

此时，public int myInt; 和 public int myInt{get;set;} 之间没有区别；两者的操作本质上相同。我们在这里开始构建一个简单的系统，允许我们为值的赋值添加一些逻辑。

为了充分利用访问器，我们需要有两个版本的变量：公开访问器和类内部保持私有的值。这确保了一定程度的封装，定义了面向对象编程的核心。

```
class GetSet
{
    private int myInt;
    public int MyInt {get{return myInt;} set{myInt = value;}}
}
```

上述代码有一个私有的 int myInt 和一个带有访问器的公开 int MyInt。这是定义变量的标准表示法，用于创建干净封装的类。它与之前的 {get;set;} 操作相同，只是将传入的数据值从公开变量重定向到类内部隐藏的私有变量。

### 7.5.2 设置事件

访问器的一个优势是能够为数字的设置添加逻辑。除了逻辑之外，还能够触发事件。与之前的第 7.5.2 节一样，我们希望将委托和事件添加到 GetSet 类中。在访问器的 set 元素内部，我们将检查是否有函数委托给处理程序，然后触发事件。

```
class GetSet
{
    public delegate void MyIntHandler(int i);
    public event MyIntHandler MyIntEvent;
    private int myInt;
    public int MyInt
    {
        get { return myInt; }
        set
        {
            myInt = value;
            //raise an event if there are
            if (MyIntEvent != null)
            {
                MyIntEvent(myInt);
            }
        }
    }
    void Start ()
    {
        GetSet gs = new GetSet();
        //assign a function to be raised when the value is changed
        gs.MyIntEvent += IntChanged;
        //set a value, this will raise an event!
        gs.MyInt = 10;
    }
    void IntChanged(int i)
    {
        Debug.Log("change! " + i);
    }
}
```

上述代码实例化新类，然后将 IntChanged() 函数添加到 GetSet 类内部的 gs.MyIntEvent 中。一旦在下一行设置了值，我们将从控制台获得以下输出。

```
change! 10
```

这是设置值的一个非常有用的结果。仔细观察事件是如何触发的，会让我们对该事件的用途有一些想法。

```
if (MyIntEvent != null)
{
    MyIntEvent(myInt);
}
```

当事件被触发时，我们传入 myInt 的值。这意味着每当 myInt 被设置时，我们都会将新值传递给事件。因此，如果 myInt 被设置为 10，事件会在知道新值 10 的情况下被触发。一旦为受保护的变量创建了合适的访问器，我们就可以用我们的新设置做一些更多技巧了。

### 7.5.3 只读访问器

编写类时，防止某些值被不当设置通常是个好主意。如果变量的值是由函数计算得出的，则无法设置该变量。在这些情况下，我们需要将该变量设为只读访问器。

```
class GetSet
{
    public delegate void MyIntHandler(int i);
    public event MyIntHandler MyIntEvent;
    private int myInt;
    public int MyInt
    {
        get { return myInt; }
        set
        {
            myInt = value;
            if(MyIntEvent != null)
                MyIntEvent(myInt);
        }
    }
    //read only!
    public int doubleInt
    {
        get { return myInt * 2; }
    }
}
```

我们可以将上述代码添加到 GetSet 类中，从而获得一个简单的系统来获取 myInt 值两倍的值。还要注意，访问器中没有包含 set;。如果我们尝试用 doubleInt = 1; 之类的内容设置 doubleInt，我们会得到以下错误。

```
Assets/Accessors.cs(65,20): error CS0200: Property or indexer 'Accessors.GetSet.doubleInt' cannot be assigned to (it is read only)
```

通过省略 set;，我们已将 doubleInt 变为只读变量。

```
void Start ()
{
    GetSet gs = new GetSet();
    gs.MyIntEvent += IntChanged;
    gs.MyInt = 10;
    Debug.Log(gs.doubleInt);
}
```

这组代码产生以下输出：

```
change! 10
20
```

这些带有 get;set; 的示例可以扩展到各种有用的技巧。我们可以防止内部值受到不良值的影响。我们可以在值更改时触发事件。并且，我们可以通过从访问器中省略 set; 来使值只读。

