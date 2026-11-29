
完成此操作后，我们只需从脚本中访问这些场景即可。

- 请打开脚本 ManagePlayerHealth：

- 按如下方式修改脚本（新代码为粗体）。

```
public void restartlevel()
{
    nbLives--;
    health = 100;
    if (nbLives >= 0) Application.LoadLevel(Application.loadedLevel);
    else Application.LoadLevel("lostScene");
}
```

接下来，我们将处理添加可收集对象并对其进行计数。

- 创建一个需要由玩家收集的球体。

- 创建一个名为 pick_me 的标签（如果尚未创建），并将其应用于此球体。

- 如果需要，可以为此球体添加颜色。

- 复制此球体九次，并将副本移动到不同位置（即，彼此远离）

然后我们将修改脚本 ManageWeapons2。

- 打开此脚本。

- 创建一个名为 score 的私有整数变量。

- 在 Start 方法中将其初始化为 0。

- 按如下方式修改 manageCollision 方法（即，在方法末尾添加以下代码）。

```
if (tagOfTheOtherObject == "pick_me")
{
    Destroy(hit.collider.gameObject);
    score++;
    if (score >= 9) Application.LoadLevel("winScene");
}
```

最后但同样重要的是，请确保已将新场景 gameLevel、winScene 和 lostScene 添加到生成设置中（如果尚未添加），以便可以相应地加载它们。

请保存此脚本（即 ManageWeapons2）并测试游戏；您应该会看到在收集所有球体后，将显示场景 winScene。

话虽如此，您可能还会注意到控制台窗口中有一条错误消息（“Object reference not set to an object”）。此错误可能发生在脚本 ManageWeapons2 和 ManagePlayerHealth 中。这是因为在加载 win 场景之前未销毁玩家。

因此我们将按如下方式修改这些脚本。

- 请打开脚本 ManageWeapons2。

- 在 Update 方法中替换以下行....

```
GameObject.Find("userInfo").GetComponent<Text>().text = weaponName[currentWeapon] + "(+" + ammo[currentWeapon] + ")";
```

... 与此代码...

```
if (GameObject.Find("userInfo") != null)
    GameObject.Find("userInfo").GetComponent<Text>().text = weaponName[currentWeapon] + "(+" + ammo[currentWeapon] + ")";
```

- 然后打开脚本 ManagePlayerHealth。

- 替换以下代码...

```
GameObject.Find("healthInfo").GetComponent<Text>().text = "Health: " + health;
GameObject.Find("livesInfo").GetComponent<Text>().text = "Lives: " + nbLives;
```

... 与此代码...

```
if (GameObject.Find("healthInfo") != null) GameObject.Find("healthInfo").GetComponent<Text>().text = "Health: " + health;
if (GameObject.Find("livesInfo") != null) GameObject.Find("livesInfo").GetComponent<Text>().text = "Lives: " + nbLives;
```

现在您可以再次测试游戏，并确保在赢得游戏后控制台窗口中没有错误出现。

## 通过脚本设置环境

本节为可选章节；但是，如果您希望从脚本生成环境，则可能会很有用；如前一节所示，您可以通过创建墙壁并将其移动到特定位置来手动设置环境；但是，有时您希望从脚本生成迷宫；这种方法有几个优点，包括：能够创建随机关卡、减少移动对象以创建迷宫所花费的时间，以及能够使用自动生成迷宫的算法；因此，接下来的说明将让您了解如何实现这一点。

要设置环境，我们将使用脚本生成一个室内关卡。

我们将按如下步骤操作：

- 创建一个表示环境的数组。

- 读取数组。

- 根据数组中读取的数字实例化对象。

那么，让我们开始吧：

- 请创建一个新场景并将其重命名为 gameLevelAuto（或您选择的任何其他名称）。

- 创建一个新立方体并将其重命名为 ground。

- 确保 ground 的缩放属性为 (100, 1, 100)，位置为 (0,0,0)。

- 如果需要，也可以为 ground 创建一个材质。

接下来，我们将创建一个用于实例化墙壁的对象。

- 创建一个新立方体。

- 将其重命名为 wall。

- 将其缩放属性设置为 (10,2,10)。

- 您也可以为此对象创建并应用蓝色材质，或使用任何其他您选择的纹理。

- 完成此操作后，您可以从此对象创建一个预制体，将此预制体重命名为 wall，并在层级窗口中停用对象 wall。

接下来，我们将创建一个用于生成迷宫的脚本。

- 创建一个新的 C# 脚本并将其重命名为 GenerateMaze。

- 打开此脚本并在类的开头添加以下代码（就在 Start 方法之前）。

```
public GameObject wall, player, npc_guard;
private int[,] worldMap = new int[,]
{
    {1, 1, 1, 1, 1, 1, 1, 1, 1, 1},
    {1, 2, 1, 0, 0, 0, 0, 0, 0, 1},
    {1, 0, 1, 0, 1, 0, 1, 0, 0, 1},
    {1, 0, 1, 0, 0, 0, 0, 0, 0, 1},
    {1, 0, 1, 1, 1, 1, 0, 0, 0, 1},
    {1, 0, 0, 0, 0, 0, 0, 0, 0, 1},
    {1, 0, 1, 0, 1, 0, 1, 1, 1, 1},
    {1, 0, 0, 1, 0, 0, 0, 0, 0, 1},
    {1, 0, 1, 0, 0, 0, 0, 0, 0, 1},
    {1, 1, 1, 1, 1, 1, 1, 1, 1, 1},
};
```

在前面的代码中：

- 我们声明三个公共 GameObject 变量，这些变量将在检查器窗口中用作占位符，以设置要与相应预制体一起实例化的对象。

- 然后我们声明一个整数数组（二维数组）。该数组的结构镜像我们想要创建的迷宫结构；例如，顶行可能是北墙，底行可能代表南墙，等等。因此，每个值为 1 表示墙壁，每个 0 表示空空间。

- 总体而言，该数组将表示我们迷宫的轮廓；1 表示墙壁，0 目前表示空空间。数组的每一行都使用带有逗号分隔值的开括号和闭括号来定义。

请将以下代码添加到 Start 方法中：

```
int i, j;
for (i = 0; i < 10; i++)
{
    for (j = 0; j < 10; j++)
    {
        GameObject t;
        if (worldMap[i, j] == 1) t = (GameObject)(Instantiate(wall, new Vector3(50 - i * 10, 1.5f, 50 - j * 10), Quaternion.identity));
        if (worldMap[i, j] == 2)
        {
            t = (GameObject)(Instantiate(player, new Vector3(50 - i * 10, 1.5f, 50 - j * 10), Quaternion.identity));
            t.name = "FPSController";
        }
    }
}
```

在前面的代码中：

- 我们声明两个整数 i 和 j；这些将引用数组中的特定行和列。例如，如果 i 等于 1 且 j = 1，我们将查看第 1 行和第 1 列。因为每个数组从 0 开始，这些实际上将是数组中的第二行和第二列。

- 然后我们创建两个循环；这些循环将遍历数组的每一行。

- 然后我们检查在数组中读取的每个元素的值。

- 如果值为 1，我们将相应地实例化一个墙壁预制体。

- 如果值为 2，我们将实例化一个玩家预制体（即，第一人称控制器）。

现在，我们只需按如下方式完成设置：

- 保存您的脚本。

- 检查它是否没有错误。

- 创建一个空对象并将其重命名为 generateMaze。

- 然后将脚本 GenerateMaze 拖放到对象 generateMaze 上。

- 完成此操作后，选择对象 generateMaze。

- 确保检查器窗口处于活动状态。

- 查看附加到此对象的脚本 GenerateMaze 中名为 wall 的参数，并将预制体 wall 拖放到此变量中。

- 将预制体 FPSController（确保它是您在前面章节中创建的那个；此预制体应位于您的 Assets 文件夹中，并包含脚本 ManageCollisionWithPlayer2 和 ManagePlayerHealth）拖放到变量 player 上。

- 将预制体 npc_guard 从项目窗口拖放到变量 guard 上。

- 您可以停用层级中已存在的对象 FPSController（如果有）。

- 您可以停用层级中已存在的对象 Main Camera。

- 最后，您还可以将预制体 UI 拖放到场景中，以便您可以查看生命值和弹药数量的信息。

- 完成此操作后，您可以运行场景，并从场景视图或游戏视图中检查布局。

![](img/1505e1cd164d9e83b2232566fbbd627b_288_0.png)

图 6-5：从上方查看的迷宫
