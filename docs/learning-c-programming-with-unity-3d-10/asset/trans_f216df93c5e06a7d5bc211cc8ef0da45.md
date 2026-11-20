

类以调用可以读取静态变量的静态函数。为了使静态函数对其他类可访问，我们还需要将静态函数设为 public。

```
using UnityEngine;
using System.Collections;
public class Zombie : MonoBehaviour
{
    static int numZombies;
    //Use this for initialization
    void Start ()
    {
        numZombies++;
        Debug.Log(numZombies);
    }
    //Logs number of zombies to the console
    public static void CountZombies ()
    {
        Debug.Log(numZombies);
    }
}
```

然后我们将在 Player 类的 Update() 函数中添加对 Zombie.CountZombies(); 的调用，以了解创建了多少个僵尸，方法是将其添加到 if (AKey) 代码块中。

```
using UnityEngine;
using System.Collections;
public class Player : MonoBehaviour
{
    //Use this for initialization
    void Start ()
    {
    }
    //Update is called once per frame
    void Update ()
    {
        //add in a check for the A key
        bool AKey = Input.GetKey(KeyCode.A);
        if (AKey)
        {
            Debug.Log("AKey");
            //calls the static function in Zombie
            Zombie.CountZombies();
        }
    }
}
```

现在，当键盘上的 A 键被按下时，我们会在控制台面板中看到一个计数，指示场景中僵尸的数量，以及 Debug.Log("AKey") 控制台日志。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_218_0.png)

打印出的 4 来自对 Zombie 的 public static void CountZombies(); 函数调用，而不是来自场景中附加到胶囊上的任何僵尸类实例。

要调用静态函数，你使用类名，而不是从类中实例化的对象的名称。如你所见，类标识符的使用方式不止一种。到目前为止，我们主要使用类名作为创建该类实例的一种方式。对于静态函数或变量，类标识符用于访问该类的静态成员。

## 5.5.4 将所有内容整合在一起

为了完善我们的 Player 类，我们应该添加移动所需的其余按键。并添加一些代码来存储和使用玩家的位置。

```
public class Player : MonoBehaviour {
    //store the position of the player
    Vector3 pos;
    //Use this for initialization
    void Start () {
        //set the position to where we start off in the scene
        pos = transform.position;
    }
    //Update is called once per frame
    void Update () {
        bool WKey = Input.GetKey(KeyCode.W);
        bool SKey = Input.GetKey(KeyCode.S);
        bool AKey = Input.GetKey(KeyCode.A);
        bool DKey = Input.GetKey(KeyCode.D);
        if(WKey) {
            pos.z += 0.1f;
        }
        if (SKey) {
            pos.z -= 0.1f;
        }
        if (AKey) {
            pos.x -= 0.1f;
        }
        if (DKey) {
            pos.x += 0.1f;
        }
        gameObject.transform.position = pos;
    }
}
```

在类级别，我们需要创建一个新的 Vector3 变量以每帧更新。因此，Vector3 pos; 将存储一个新的 Vector3，使用它我们可以更新单个值。在玩家类的 Start() 函数中，我们希望将 pos 的初始值设置为对象在场景中的起始位置。该值存储在 transform.position 中；这对于 Unity 3D 场景中几乎任何 GameObject 都适用。

在开始任何任务时，我们需要收集和保留数据。因此，在 Zombie.cs 类中，我们将添加一些新变量。

```
public static int numZombies;
public bool die;
public GameObject player;
public float speed = 0.01f;
```

我们将使用 bool die 在僵尸离玩家太近时销毁它。也许这些僵尸是自毁僵尸；我们暂时采用一种简单的方法来递减 numZombies 值。然后，我们将需要使用 GameObject player 变量来跟踪玩家。将 bool die 设为 public，我们就可以从编辑器中测试此功能。

为了填充我们创建的数据，我们将需要使用僵尸的 Start() 函数。

```
void Start ()
{
    player = GameObject.Find("Main Camera");
    numZombies++;
    Debug.Log(numZombies);
}
```

因此，我们添加 player = GameObject.Find("Main Camera"); 以使用名为 Find() 的 GameObject 静态函数。目前不需要知道这个函数如何或为什么工作。我们更感兴趣的是如何使用 player 对象，或者更准确地说是场景中的 Main Camera。

添加这些行后，是时候在僵尸类的 Update() 函数中添加一些工作了。

```
void Update ()
{
    Vector3 direction = (player.transform.position - transform.position).normalized;
    float distance = (player.transform.position - transform.position).magnitude;
}
```

我们想要获取一些需要在每帧更新的更多信息。首先是 direction；我们通过从僵尸的位置减去玩家的位置来获取 Vector3 direction。然后将该值 .normalized，以给我们一个在任何方向上都不超过 1 的值。

之后，我们需要获取从僵尸到玩家的距离。这是通过计算玩家位置减去僵尸位置来完成的；然后我们使用 .magnitude 将该 vector3 转换为 float 距离。我们将在后面详细介绍这类函数的工作原理。

在为函数的其余部分构建一些数据后，我们可以设置一些语句来采取行动。

```
Vector3 move =
    transform.position + (direction * speed);
    transform.position = move;
```

接下来，我们将获取 direction，然后将其乘以我们之前设置的一个变量。float speed = 0.01f; 正在用于乘以 direction，这样 move 就会减速。因此，我们创建一个名为 move 的新变量，然后将僵尸的 transform.position 设置为 transform.position + (direction * speed);，这将使僵尸缓慢地朝玩家移动。

从那里，我们可以使用 distance 来检查何时让僵尸死亡。

```
if(distance < 1f)
{
    die = true;
}
```

我们将设置一个任意距离 1f。因此，如果 distance 小于此数字，我们将 die 设置为 true；以完成语句。当 die 在类开头声明为 public bool die; 时，它会自动初始化为 false。为了更清晰，我们本可以使用 public bool die = false;，但这没有必要，因为新的 bool 值在创建时始终初始化为 false，除非动态初始化为其他值。

```
if(die)
{
    numZombies--;
    Destroy(gameObject);
}
```

最后，当 if (die) 为 true 时，我们将使用 numZombies--; 将 numZombies 递减 1。这会获取 numZombies 的先前值，将其减 1，然后将 numZombies 设置为新值 numZombies - 1。之后，我们使用 Destroy() 函数销毁脚本附加到的 gameObject。

Zombie.cs 中完整的 Update() 函数应如下所示。

```
void Update ()
{
    Vector3 direction =
        (player.transform.position - transform.position).normalized;
    float distance =
        (player.transform.position - transform.position).magnitude;
    Vector3 move = transform.position + (direction * speed);
    transform.position = move;
    if(distance < 1f)
    {
        die = true;
    }
    if (die)
    {
        numZombies--;
        Destroy(gameObject);
    }
}
```

这段代码创建了一种将胶囊推向场景中 Main Camera 的移动。为了表明 numZombies 静态变量可被场景中任何新脚本访问，我们将创建一个新的 ZombieSpawner.cs 文件，并将其与一个新的立方体对象一起放入场景中。

我通过选择 GameObject → Create Other → Cube 创建了一个新的立方体。立方体放入场景后，我在 Inspector 面板的 Transform 组件下将 x、y 和 z 设置为 0，将其移回世界中心。之后，我为其添加了一个名为 ZombieSpawner.cs 的新脚本。

在新的 .cs 文件中，我将以下代码添加到了 Update() 函数中。

```
void Update ()
{
    if (Zombie.numZombies < 4)
    {
        GameObject go =
        GameObject.CreatePrimitive(PrimitiveType.Capsule);
        go.AddComponent(typeof(Zombie));
        go.transform.position = transform.position;
    }
}
```

在 if (Zombie.numZombies < 4) 语句中，检查僵尸类中的静态 numZombies 值。这是从 ZombieSpawner.cs 对该值的直接访问，之所以可能，仅仅是因为该值被设置为 static，因此我们才能从任何其他类检查其值。

当值小于 4 时，我们遵循告诉脚本创建新 GameObject go 的语句。这会创建一个新的 PrimitiveType.Capsule，然后向其添加一个 Zombie 组件。

当你单击顶部的播放图标以在编辑器中开始游戏时，我们将获得以下行为。

![](img/fc1e5b55978e26b4db2b4ac157cca8cd_221_0.png)

