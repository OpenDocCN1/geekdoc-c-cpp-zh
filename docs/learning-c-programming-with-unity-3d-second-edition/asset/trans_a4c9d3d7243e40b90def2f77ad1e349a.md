

life 或 money。可以肯定的是，每次循环遍历 switch 语句时，我们都会等待一秒钟，然后检查 life 是否小于等于 0，并销毁 gameObject。

当我们查看传入委托函数的参数时，我们会检查名称并将函数分配给 Life 或 Money。这可以扩展到您的类可能拥有的任意数量的属性。

```
int BeBorn(int life)
{
    Debug.Log("You've got one life...");
    return life + 10;
}
```

```
int GoToWork(int money)
{
    Debug.Log("You're Welcome.");
    return money + 10;
}
```

```
int Accident(int life)
{
    Debug.Log("Oops.");
    return life - 5;
}
```

```
int PayTaxes(int money)
{
    Debug.Log("Thankyou come again.");
    return money / 2;
}
```

```
int Die(int life)
{
    return life - life;
}
```

Person 存储了上述函数。每个函数都按您预期的方式作用于参数。不同的函数使用 enqueue 分配给 Person 的待办事项列表。

```
GameObject capsule = GameObject.CreatePrimitive(PrimitiveType.Capsule);
Person bob = capsule.AddComponent<Person>();
Func<int, int> born = BeBorn;
Func<int, int> work = GoToWork;
Func<int, int> accident = Accident;
Func<int, int> taxes = PayTaxes;
Func<int, int> death = Die;
bob.ThingsToDo.Enqueue(born);
bob.ThingsToDo.Enqueue(work);
bob.ThingsToDo.Enqueue(accident);
bob.ThingsToDo.Enqueue(taxes);
bob.ThingsToDo.Enqueue(death);
bob.DoTheThings();
```

一旦人员的队列被填充，就会调用函数 DoTheThings()，队列开始其调用过程。

![](img/c2d973d966e3bd0374c67db0671bafd0_636_0.png)

随着队列的每一次处理，我们走过 Person 短暂而悲惨的一生。尽管这里发生的事情看似平淡，但我们理所当然地认为我们知道 life 和 money 会发生什么，除了死亡和纳税。Person 完全不知道函数将要做什么。我们只掌握传入参数所请求的信息，而 Person 将其 life 和 money 分配给传入函数，却不知道它会做什么。

结果仍然很清楚，我们看到了传入函数的名称，这是我们本可以处理的内容。但如果我们事先不知道要期待什么，那也就无关紧要了。重要的收获是，我们只知道函数参数的名称。

```
void LifeInMoneyOut(int life, out int outMoney)
{
    outMoney = life * 2;
}
```

```
delegate void InOutDelegate<T, U>(T input, out U output);
InOutDelegate<int, int> lifeInMoneyOut;
```

函数中命名的其他参数可以被分配，以更改从分配函数中发现和使用函数的方式。

## 8.7.3 我们学到了什么

为了探索这样一个想法：一个类可能拥有一系列属性，而传入的委托可能希望修改这些属性，我们可以仅通过反射来实现。

```
class HasStuff
{
    public int number = 0;
    public Vector3 position = Vector3.one;
    public GameObject gameObject = new GameObject();
}
```

在 HasStuff 类中，我们有几个类成员：一个 number、一个 position 和一个 gameObject。这些是反射可以找到的成员名称。为了匹配这一点，设置了一个镜像属性名称的委托。

```
delegate void ThreeInputs<T, U, V>(T A, U B, V C);
ThreeInputs<int, Vector3, GameObject> GiveThreeInputs;
void TheThreeThings(int number, Vector3 position, GameObject gameObject)
{
    Debug.Log("Got called!");
    Debug.Log(number + " " + position + " " + gameObject);
}
```

输入参数 number、position 和 gameObject 也可以通过反射看到。我们可以遍历类的属性，并将它们与委托的属性进行比较。

```
public void CheckOnStuff()
{
    GiveThreeInputs = TheThreeThings;
    Delegate threeIns = GiveThreeInputs;

    var delegateMethodInfo = threeIns.GetMethodInfo().GetParameters();
    var myFields = this.GetType().GetFields();
    object[] pars = new object[delegateMethodInfo.Length];

    for (int i = 0; i < delegateMethodInfo.Length; i++)
    {
        for (int j = 0; j < myFields.Length; j++)
        {
            if (delegateMethodInfo[i].Name.Equals(myFields[j].Name))
            {
                pars[i] = myFields[i].GetValue(this);
            }
        }
    }

    threeIns.DynamicInvoke(pars);
}
```

这里似乎发生了一点小魔法。数组 object[] pars 通过按名称获取类的属性来填充。类的属性被转换为数组中的一个对象。threeIns 委托在 DynamicInvoke 调用中被分配参数数组。类中与委托参数名称匹配的字段被组装并调用。

```
HasStuff hasStuff = new HasStuff();
hasStuff.number = 42;
hasStuff.position = new Vector3(3, 5, 7);
hasStuff.gameObject = new GameObject("magic");
hasStuff.CheckOnStuff();
```

hasStuff 的值被设置为某个唯一值。然后分配委托。委托的值与类的字段进行名称检查。当找到匹配的字符串名称时，值被添加到数组中。委托使用填充了类属性的对象数组被调用。

```
Got called!
UnityEngine.Debug:Log(Object)
42 (3.0, 5.0, 7.0) magic (UnityEngine.GameObject)
UnityEngine.Debug:Log(Object)
```

## 8.8 动态类型

C# 通常是一种强类型语言。正如我们通过 var 所见，存储在变量中的数据类型并不总是明确定义的。var 类型在接收到值后才被定义。当分配的值被假设为会变化时（如 Linq 值的情况），这很有用。dynamic 类型则略有不同。

打开 Dynamic_Scene，找到附加到同名游戏对象上的 Dynamic 脚本。dynamic 类型与 var 不同，可以随时重新分配给任何东西。这违背了强类型语言的含义。尤其是因为 GetType() 函数不会返回任何线索表明变量存储在一个未设置类型中。

```
dynamic d = "im a string";
Debug.Log(d.GetType());
// System.String
d = 1;
Debug.Log(d.GetType());
// System.Int32
d = (Action)(() => { });
Debug.Log(d.GetType());
// System.Action
```

dynamic 不常用，为了清晰起见，不应频繁使用。定义类型的做法很重要。类型定义和使用限制了变量意外更改。即使使用泛型类型，<T> 在赋值时成为一种类型，赋值后类型无法更改。

在大多数情况下，变量一旦赋值或创建，就会保持静态或不变。dynamic 类型可以更改。这可能引入的混乱允许 Visual Studio 本可能捕获的错误。动态变量会跳过编译时错误检查；请谨慎使用。

```
d = 1;
d++;
Debug.Log(d.GetType() + " " + d);
// System.Int32 2

d = d / Mathf.PI;
Debug.Log(d.GetType() + " " + d);
// System.Single 0.6366197
```

在某些情况下，dynamic 甚至可以在没有特定赋值的情况下更改类型。通过将 int 除以 float，类型会被重新分配。类型突变发生而没有错误或警告。这种行为模仿了 LUA 或 Python 等其他语言，其中变量的类型随赋值而变化。

```
/* in Visual Studio we don't get an error     */
/* only when you run the game, will an error  */
/* be produced!                               */
d = 1;
d = "im a string again!";
d++;

// RuntimeBinderException:
// Operator '++' cannot be applied to operand of type 'string'
```

dynamic 类型引起问题的地方在于，当变量以意外的方式使用时。存储在 dynamic 变量中的数据仍然作为特定类型运行，因此 ++ 等操作无法在字符串上工作。尽管在大多数情况下，错误会在游戏运行前由 Visual Studio 捕获。

## 8.8.1 ExpandoObject

dynamic 更改类型的独特能力可以进一步扩展。System.Dynamic 命名空间包含一个名为 ExpandoObject 的奇怪对象。

```
dynamic expando = new System.Dynamic.ExpandoObject();
expando.thing = "I'm a thing";
expando.dodad = 1;
expando.widget = 1.0f;
expando.gizmo = (Action)(()=>{ Debug.Log(expando.thing);});

Debug.Log(expando.thing.GetType() + " " + expando.thing);
// System.String I'm a thing
Debug.Log(expando.dodad.GetType() + " " + expando.dodad);
// System.Int32 1
Debug.Log(expando.widget.GetType() + " " + expando.widget);
// System.Single 1
expando.gizmo();
// im a thing

