

```
int[] scores = new int[10];
int i = 0;
while (i < 10)
{
    scores[i] = UnityEngine.Random.Range(0, 100);
    Debug.Log(scores[i]);
    i++;
}
```

使用这段代码，我们使用了一个名为 Random 的函数，并使用其成员函数 Range，将其设置为 0 到 100 之间的值。索引是通过在循环开始前设置为 0 的 i 来选择的。循环从 scores[0] 被设置为 0 到 100 之间的随机数开始。在 while 块结束时，i 会加 1，然后 while 循环重新开始。不过，下一次，我们将 scores[1] 设置为 0 到 100 之间的随机数。

## 5.8.4.2 获取数组值

每次，我们都会从 scores[i] 获取值进行打印。我们可以通过以下示例使其更加清晰。

```
int[] scores = new int[10];
scores[0] = 10;
int i = 0;
while (i < 10)
{
    scores[i] = UnityEngine.Random.Range(0, 100);
    int score = scores[i];
    Debug.Log(score);
    i++;
}
```

如果添加 int score = scores[i]; 这一行，我们将获取到 scores[i] 中找到的值作为分数。数组中的每个值都独立于存储在数组中的其他值。因为我们能够将 scores[1] 条目作为带有索引值的单个对象来使用，所以我们能够用更少的代码行完成大量工作。

数组是具有多种用途的简单对象。我们将在第 5.11.3 节中探讨一个相当有趣的用途，但目前，我们只能在数组中玩一些数字了。

## 5.8.5 我们学到了什么

数组不仅用于存储分数，而且很有用。场景中每个怪物的数组将使找到离玩家最近的怪物变得更容易。与处理许多单独的变量相比，将它们分组在一起更容易。数组使用得非常频繁，以至于有专门的循环使处理数组变得非常简单。

## 5.9 跳转语句：Break 和 Continue

打开 JumpStatementsBreakAndContinue_Scene 并打开场景中的相应脚本。循环通常用于遍历一系列匹配的数据。在许多情况下，我们正在数据中查找特定模式，并将根据我们筛选的数据更改想要执行的操作。在大多数情况下，常规 if 语句是最容易使用的。当我们的逻辑变得更详细并且需要向代码添加更复杂的行为时，我们需要开始添加特殊关键字。

当我们遇到正在寻找的那一件事，或者也许是正在寻找的第一件事时，我们可能希望停止可能更改结果的 for 循环。在这种情况下，我们使用 break; 关键字。

## 5.9.1 基本示例

添加到脚本中 BreakAndContinue() 函数的以下代码演示了 break 关键字的基本效果。

```
for (int i = 0; i < 100; i++)
{
    Debug.Log(i);
    if (i > 10)
    {
        break;
    }
}
```

运行这段代码时，我们会得到从 1 到 11 的打印输出，并且由于 11 大于 10，for 循环将停止。在 for 循环的第二个参数中，我们有 i < 100，因为我们假设 Debug.Log(i); 会一直工作到我们达到 99 之前 for 循环正常退出。但是，由于我们有在 i 达到 100 之前将我们从 for 循环中跳出的 if 语句，我们只在控制台中得到 1–11 的打印输出。当然，使用 break 的原因不仅仅是缩短 for 循环。

## 5.9.1.1 Continue

```
for (int i = 0; i < 100; i++)
{
    Debug.Log(i);
    if (i > 10)
    {
        Debug.Log("i is greater than 10!");
        continue;
    }
}
```

continue 关键字更改循环开始下一次迭代的时间。与 break 终止循环不同，continue 关键字告诉循环跳过其余代码并正常继续。在上面的循环中，Debug.Log("Got Past Continue"); 仅在循环的前 10 次迭代中出现。一旦 i 大于 10，continue 关键字就会中断循环执行并跳过 for 循环中的其余代码。

continue 允许 for 循环完成迭代，而 break 在循环完成迭代之前逃出 for 循环。

## 5.9.2 ZombieData

break 关键字通常用于停止一个过程。通常，当我们遍历一组数据时，我们可能正在寻找特定的东西；当我们找到它时，我们需要对其进行处理。如果我们创建一个僵尸数组，我们需要为它们分配一些特定的僵尸行为。因此，我们可能会创建一个新的 ZombieData.cs 类，其中可能包含一些僵尸信息。

```
using UnityEngine;
public class Zombie : MonoBehaviour
{
    public int HitPoints;
}
```

这是一个非常简单的僵尸类，除了一些 HitPoints 之外什么都没有。其余部分留给你的游戏设计来填充。然后，在新的 JumpStatementsBreakAndContinue.cs 脚本的 UseZombieData() 函数中，将创建并放置 gameObjects。其中一些带有 Zombie 数据，有些则没有。

```
gameObjects = new GameObject[10];
for (int i = 0; i < 10; i++)
{
    //make a game object
    GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube);
    //find a random place for it
    Vector3 position = new Vector3();
    position.x = UnityEngine.Random.Range(-10, 10);
    position.z = UnityEngine.Random.Range(-10, 10);
    go.transform.position = position;
    //name it something unique
    go.name = i.ToString();
    if (i % 2 == 0)
    {
        // pick every other one to be a zombie
        Zombie z = go.AddComponent(typeof(Zombie)) as Zombie;
        // assign a random value to the hit points
        z.hitPoints = UnityEngine.Random.Range(1, 20);
    }
    //add the game object to the array
    gameObjects[i] = go;
}
```

Start() 中的 for 循环创建 10 个新游戏对象，暂时存储为 go。这是通过 GameObject go = GameObject.CreatePrimitive(PrimitiveType.Cube); 完成的，我们正在创建 10 个立方体原始体。然后，我们使用 Vector3 position = new Vector3(); 创建一个新的 Vector3()。一旦 position 被创建，我们使用 Random.Range (-10, 10); 为 x 和 z 赋予 -10 到 10 之间的新值，然后使用 transform.position = position 将位置分配给新游戏对象 go。为了清晰起见，我们使用 go.name = i.ToString(); 为每个 go 命名，名称取自 for 循环中的迭代编号。一旦新游戏对象被创建，我们将其分配给类级别的名为 gameObjects 的数组。

然后，我们遇到 if (i % 2 == 0) go.AddComponent(typeof(Zombie));，如果 i % 2 为 0，则为每个 go 分配一个新的 Zombie 对象。i % 2 是检查数字是偶数还是奇数的巧妙方法。因此，在这种情况下，如果数字是偶数，则分配一个新的 Zombie。否则，不分配 Zombie。这意味着一半的立方体不是僵尸。创建僵尸后，我们为其分配一个随机的 hitPoints 值。

## 5.9.3 再次使用 Foreach

在正常的游戏设置中，场景中可能有多种不同类型的对象。有些对象可能是僵尸，而其他对象可能是正在逃离僵尸的无辜人类。我们正在创建一些游戏对象来模拟更正常的游戏设置。

```
foreach (GameObject go in gameObjects)
{
    Zombie z = (Zombie)go.GetComponent(typeof(Zombie));
    if (z == null)
    {
        /* if we don't find a zombie skip
         * the game object and move on to
         * the next one in the array.
         */
        continue;
    }

    if (z.hitPoints > 10)
    {
        Debug.Log("This has more than 10 hit points: " + z.name);
        break;
    }
}
```

现在，仅为了以某种逻辑方式同时使用 continue 和 break，我们使用数组通过 foreach (GameObject go in gameObjects) 检查我们的游戏对象列表。第一行 Zombie z = (Zombie)go.GetComponent(typeof(Zombie)) 将一个 Zombie 分配给变量 z。下一行做了一件有趣的事情。

在这里，z 很有用，在这种情况下，如果数组中的对象没有 Zombie，那么 z 不会被分配任何内容。当 z 没有被分配任何内容时，其数据保持为 null。因此，在这种情况下，如果数组中我们正在查看的对象没有分配僵尸数据，那么我们将执行 continue，或者在这种情况下，返回循环顶部，并移动到数组中的下一项。Continue 意味着留在循环中，但跳过数组中的下一项。

如果 Zombie z 存在，那么我们移动到下一行，并且不会触发 continue。因此，我们可以检查 z.hitPoints 是否大于 10；如果是，那么我们将完全停止循环。这让我们知道至少有一个僵尸拥有超过 10 点生命值。

此循环的结果会打印出偶数编号的游戏对象，如果遇到拥有超过 10 点生命值的对象，则停止命名它们。

对于 AI（人工智能）角色，了解场景中哪些对象是僵尸会很有用。你的僵尸也应该知道场景中哪些对象是玩家。在你的僵尸行为代码中，你可能会使用类似以下的内容。

```
foreach (Player p in players)
{
    if (p == null)
    {
        continue;
    }
}
```

