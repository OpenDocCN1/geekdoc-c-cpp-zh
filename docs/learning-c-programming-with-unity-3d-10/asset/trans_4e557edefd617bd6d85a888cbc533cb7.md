

```
//Update is called once per frame
void Update ()
{
    Obstacle.UpdatePosition(-0.1f);
    treadMillUpdates();
}
```

一旦所有对象函数都分配给了委托，你只需使用一行代码即可更新所有对象。Obstacle.UpdatePosition() 会更改所有对象的 z 位置，而 treadMillUpdates() 则会将位置设置为更新后的数据。

```
using UnityEngine;
using System.Collections;
public class TreadmillManager : MonoBehaviour
{
    class Obstacle
    {
        GameObject obstacle;
        public enum MovementType
        {
            Static,
            Wave,
            Left,
            Right,
        }
        MovementType movementType;
        static float zposition;
        private float myZposition;
        //constructor
        public Obstacle(PrimitiveType primitive, MovementType movement)
        {
            obstacle = GameObject.CreatePrimitive(primitive);
            movementType = movement;
            myZposition = Random.Range(-10f, 10f);
            obstacle.transform.position =
            new Vector3(Random.Range(-10f, 10f),
            Random.Range(-10f, 10f),
            Random.Range(-10f, 10f));
        }
        //move the obstacle
        public static void UpdatePosition(float z)
        {
            zposition += z;
        }
        public void DrawObstacle()
        {
            Vector3 pos = obstacle.transform.position;
            pos.z = (zposition + myZposition) % 10f;
            obstacle.transform.position = pos;
        }
    }
    private Obstacle[] obstacles;
    public int ObstacleCount = 10;
    delegate void UpdateObstacles();
    UpdateObstacles treadMillUpdates;
    //Use this for initialization
    void Start ()
    {
        obstacles = new Obstacle[ObstacleCount];
//creates a new array of the size requested
for (int i = 0; i < ObstacleCount; i++)
{
    obstacles [i] =
    new Obstacle(PrimitiveType.Sphere,
    Obstacle.MovementType.Static);
    treadMillUpdates += 
    new UpdateObstacles (obstacles [i].DrawObstacle);
}
}
//Update is called once per frame
void Update ()
{
    Obstacle.UpdatePosition(-0.1f);
    treadMillUpdates();
}
}
```

跑步机效果的完整代码现在看起来相当简单。我们使用了一些相当复杂的概念。委托函数有助于减少我们需要完成的工作量，以确保数据流保持一致。我们可以使用额外的 `for` 或 `while` 循环，但当我们需要开始添加功能时，这会增加复杂性和挑战。即使将障碍物数量增加到 1000，这里的性能仍然相当好。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_524_0.png)

### 7.10.4 我们学到了什么

当我们向工具箱中添加新技巧时，需要考虑如何使用它们。即使这些技巧不过是组织性的，甚至仅用于练习，使用它们也很重要。练习是我们提高编码技艺的唯一方式。每学习一种新工具，都应该去使用它。

这并不总是能带来更好的结果。在许多情况下，不当使用这些技巧中的一些，可能会给其他程序员带来问题，当他们遇到你使用的一些有趣的新编程技巧时。只有积累了一些经验后，你才能更恰当地部署这些技巧。在此之前，请经常使用它们，直到你发现需要使用不同技巧的情况。

## 7.11 预处理器指令

我们生活在一个计算机多样化的时代，PC 和移动设备必须共享代码。作为游戏开发者，更重要的一点是，我们必须考虑 Unity 3D 编辑器与编辑器生成的 Unity 3D 游戏之间的差异。

用于启用或禁用代码块的系统称为预处理器指令，它在某种程度上像注释，可以使用逻辑来绕过或启用代码块。

要使用它们，我们将在一个名为 Preprocessor 的新 Unity 项目中开始。就我们的用途而言，Unity 3D 编辑器一直是我们的主要开发测试环境。然而，Unity 3D 的主要目标是制作游戏，而不仅仅是学习 C#。

### 7.11.1 基本示例

要跟进，请使用 Directives 项目。使用 C# 并创建一个附加到 Main Camera 的新 C# 文件。我们将在新的 C# 文件中添加以下代码：

```
#define TESTING
using UnityEngine;
using System.Collections;
public class Preprocessor : MonoBehaviour
{
    //Use this for initialization
    void Start ()
    {
        #if TESTING
        Debug.Log("just testing");
        #endif
        Debug.Log("normal behavior");
    }
    //Update is called once per frame
    void Update ()
    {
    }
}
```

在 C# 类的最顶部，我们必须使用 #define 来创建一个新指令。在此示例中，我们使用 #define TESTING 来指示我们可能正在测试代码中的特定内容。一旦预处理器指令被定义，就可以在类的其余部分中使用它。

继续往下看，我们在 Start() 函数中使用 #if TESTING，后跟 Debug.Log("just testing")，然后用 #endif 来结束指令执行的语句。这段代码的结果让我们可以轻松地选择代码块进行开启和关闭。

```
just testing
UnityEngine.Debug.Log(Object)
Preprocessor:Start () (at Assets/Preprocessor.cs:10)
normal behavior
UnityEngine.Debug.Log(Object)
Preprocessor:Start () (at Assets/Preprocessor.cs:12)
```

上面的代码是将 #define TESTING 放在类顶部时的输出。事情变得更有趣了。如果我们注释掉 #define TESTING 并保持其余代码不变，我们会得到一个表现得好像 Debug.Log("just testing") 不存在的结果。

你可能还会注意到，一旦顶部的 #define TESTING 被注释掉，#if TESTING 和 #endif 之间的行看起来也被注释掉了！当代码运行时，just testing 日志不会发送到控制台，因为未定义 TESTING。当然，你也可以检查这种情况。如果我们让 //#define TESTING 保持注释状态，当使用以下预处理器时，测试代码将生效：

```
#if !TESTING
    Debug.Log("just testing");
#endif
```

上面的 #if !TESTING，或者说“如果不是测试”，现在会再次将 just testing 发送到控制台。像这样的预处理器可以用来根据其周围的代码是否需要，从编译中完全省略代码。

```
//#define TESTING
using UnityEngine;
using System.Collections;

public class Preprocessor : MonoBehaviour
{
    // Use this for initialization
    void Start ()
    {
        #if TESTING
            Debug.Log("just testing");
        #endif
        Debug.Log("normal behavior");
    }
}
```

这就是为什么它被称为预处理器指令。根据指令的设置方式，你可以从代码的各个版本中省略整个代码部分。值得注意的是，你必须将所有 #define 指令语句放在类中任何其他标记出现之前，因此所有 #define 语句都必须出现在类文件的顶部。

使用 #if 预处理器是一种聪明的方法，用于根据程序员添加或删除各种 #define 指令来管理哪些代码被执行。然而，在 Unity 3D 中，我们有一组非常有用的预定义指令。

### 7.11.2 UNITY_EDITOR

在 Directives.cs 文件中，查看出现 #if UNITY_EDITOR 的那一行。

```
#if UNITY_EDITOR
    Debug.Log("i'm an editor only message");
#endif
```

UNITY_EDITOR 指令仅在代码在编辑器中运行时定义。已定义的不同符号的完整列表可以在 Unity 3D 网站上找到。其他已定义的符号包括 Unity 3D 版本号和游戏运行的平台。

当游戏在独立模式或移动设备上运行时，UNITY_EDITOR 指令不存在，因此任何 #if UNITY_EDITOR 预处理器指令内部的代码都将跳过编译到游戏中。在编辑器中运行时拥有特定行为通常很有用。如果你在编辑器中测试时发现自己在更改数字，这可以加快测试速度。

```
public int health = 10;
void Start ()
{
#if UNITY_EDITOR
    health = 1000;
#endif
}
```

