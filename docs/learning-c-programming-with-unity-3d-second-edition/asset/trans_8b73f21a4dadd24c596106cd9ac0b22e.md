

## 5.5.2 静态变量

让我们从一个简单的概念开始：静态变量。沿用我们之前的烤面包机类比，工厂中制造的每台新烤面包机都有唯一的身份。每个制造出的单元都会有不同的序列号。一旦进入某人的家中，烤面包机被使用的次数、它们何时被打开并开始烤面包，以及它们在世界上的位置，都各自独特。它们共享的是存在的烤面包机总数。

static 关键字意味着函数或变量对其声明所在的类是全局的。为了说明这一点，通过将变量声明为 static，例如 static int i;，你表示想要使用 int i，而无需创建变量所在类的实例。对类的每个实例都唯一的变量称为实例变量。类的所有实例都会共享静态变量的值，无论它们的实例化值如何。

如果我们创建一群僵尸，可能会发现维持一定数量的僵尸很重要。太多的话，计算机会跟不上；太少的话，玩家会到处找不到射击目标。为了方便起见，我们可以让每个僵尸与所有其他僵尸建立心灵感应连接。程序员会称其为静态变量或静态函数。

正如我们所见，变量通常生命短暂且相互隔离。例如，在强大的 for 循环中使用的变量仅存在于 for 循环的代码块内。一旦循环结束，for 循环中的变量就不再使用，也无法在循环外访问。

```
for (int i = 0; i < 10; i++)
{
    Debug.Log(i); // prints 1 to 10
}
// i no longer exists.
Debug.Log(i); // i is undefined.
```

现在我们基于类创建对象，需要让这些类以更方便的方式相互交互。为了跟踪场景中不死僵尸的数量，我们可以让玩家来跟踪；每当创建或销毁一个僵尸时，都可以向玩家发送一条消息。

让 Player 类来跟踪重要的僵尸数据很别扭。与僵尸相关的数据应保留在僵尸类中，不相关的类不应该以这种方式相互依赖。你的代码越分散，调试时遇到的问题就越多。创建自包含的类很重要，可以防止形成相互依赖的代码网络，有时被称为意大利面条代码。

请记住，当创建对象时，它是从单个原始蓝图实例化的，该蓝图可以包含类中每个实例之间共享的一些变量。使用静态变量，实例化的情况可以与蓝图通信，从而从中创建的任何新实例之间建立共同连接。

### 5.5.2.1 基本示例

```
public class Zombie : MonoBehaviour
{
    public static int numZombies;
    void Start ()
    {
        numZombies++;
    }
}
```

在这里，在一个看起来相当简单的僵尸类中，我们在标识为 numZombies 的 int 之前放置了 static 关键字。这条语句将 int numZombies（通常仅限于此类）转换为在所有僵尸之间共享的 int。随着 Unity 3D 创建更多僵尸，每个僵尸在类被实例化后都会调用一次其 Start() 函数：numZombies 递增 1。

![](img/c2d973d966e3bd0374c67db0671bafd0_241_0.png)

将上述代码附加到一组不同的胶囊上后，我们将能够更好地通过代码查看场景中有多少僵尸。只需确保每个胶囊都附加了僵尸脚本即可。

```
void Start ()
{
    numZombies++;
    Debug.Log(numZombies);
}
```

每个 Zombie 的 Start() 函数中的 Debug.Log() 函数会打印出 numZombies 的值。每个新的 Zombie 实例都会递增同一个 numZombies 变量。

![](img/c2d973d966e3bd0374c67db0671bafd0_241_1.png)

通过了解周围有多少僵尸，你可以改变僵尸的行为，也许会让它们更具攻击性。也许只有在生成五个僵尸后，它们才会聚在一起表演一段舞蹈。拥有共享属性使跟踪类似变量变得容易得多。

当运行相同的代码但在 numZombies 变量前没有 static 时，结果如下：

![](img/c2d973d966e3bd0374c67db0671bafd0_242_0.png)

numZombies 的值对僵尸类的每个实例都是独立的。当创建每个新的 Zombie 实例时，其 numZombies int 会独立初始化为 0。当在每个僵尸实例中调用 Start() 函数时，numZombies 值会独立地从 0 递增到 1。因此，当 white、rob 和 stubbs 调用各自的 Start() 函数时，它们各自的 numZombies int 实例会被递增，numZombies 不会为所有僵尸递增，因为它不是 static 的。

这是一个有趣的概念。到目前为止，我们一直将类视为封装的独立实体。使用 static 关键字，有一种方法可以通过变量让分离的对象相互连接。这就引发了一个问题：函数也能这样做吗？

## 5.5.3 静态函数

静态函数代表其所属类的所有实例行动。它们仅与类的静态变量一起工作。如果我们用一个新的静态函数扩展僵尸类，就可以使用僵尸类来调用可以读取静态变量的静态函数。为了使静态函数对其他类可访问，我们还需要将静态函数设为 public。

```
public static void CountZombies()
{
    Debug.Log(numZombies);
}
```

然后我们将添加对 Zombie.CountZombies(); 的调用，以便在静态类的 Update() 函数中找出已创建多少僵尸，方法是将其添加到 if (aKey) 代码块中。

```
bool aKey = Input.GetKey(KeyCode.A);
if (aKey)
{
    Zombie.CountZombies();
}
```

现在，当键盘上的 A 键被按下时，我们会在控制台面板中打印出一个计数，指示场景中僵尸的数量，并伴随 Debug.Log("Akey"); 控制台日志。

![](img/c2d973d966e3bd0374c67db0671bafd0_243_0.png)

打印出的数字来自对 Zombie 的 `public static void CountZombies();` 函数调用，而不是来自场景中附加到胶囊上的任何僵尸类实例。

要调用静态函数，你使用类名，而不是由僵尸类创建的实例化对象的名称。如你所见，类标识符的使用方式不止一种。到目前为止，我们主要使用类名来创建该类的实例。使用静态函数或变量时，类标识符用于访问该类的静态成员。

## 5.5.4 综合示例

要使用我们的僵尸构建一个简单的示例，我们希望它在场景中追逐玩家。为此，我们将打开 Chapter5 项目中的 Zombie_Scene，并添加到我们一直在使用的僵尸脚本中。场景中 Robo 角色附加了一个 Player 脚本。为了找到玩家，我们将使用与之前相同的技术，即使用 FindObjectsOfType()。

```
public Player player;
private void Update()
{
    if (player == null)
    {
        /* Find the player */
        player = FindObjectsOfType(typeof(Player)) as Player;
    }
}
```

一旦我们掌握了附加到 Player GameObject 上的脚本，现在就可以添加一个方法来移动我们的僵尸到玩家处。为了使用 MoveToPlayer 函数，我们将以下内容添加到 Update() 中。

```
if (player != null)
{
    MoveToPlayer();
}
```

通过检查玩家不为 null，我们确保对玩家对象的引用存在且不为 null。开始时，我们的 MoveToPlayer 将如下所示：

```
void MoveToPlayer()
{
}
```

如果你还记得我们为 MoveToPoint 脚本使用的系统，我们在这里也会做同样的事情。

```
void MoveToPlayer()
{
 Vector3 playerPos = player.gameObject.transform.position;
 Vector3 towardPlayer = playerPos - transform.position;
 transform.position = Vector3.Lerp(transform.position, playerPos, Time.deltaTime);
 Quaternion direction = Quaternion.LookRotation(towardPlayer, transform.up);
 transform.rotation = Quaternion.Slerp(transform.rotation, direction, Time.deltaTime * 5f);
}
```

此时，按下编辑器中的播放按钮应该会有一群僵尸向玩家行进。

![](img/c2d973d966e3bd0374c67db0671bafd0_244_0.png)

既然僵尸已经在移动，是时候让玩家移动了。为此，我们将使用简单的 WASD 来移动机器人。

```
public class Player : MonoBehaviour
{
 void Update()
 {
 bool w = Input.GetKey(KeyCode.W);
 bool a = Input.GetKey(KeyCode.A);
 bool s = Input.GetKey(KeyCode.S);
 bool d = Input.GetKey(KeyCode.D);
 }
}
```

接下来，为输入的 x 轴和 y 轴创建一个值。这些值用于添加到角色的位置上。

