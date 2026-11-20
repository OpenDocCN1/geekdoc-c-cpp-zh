
## 步骤 1：创建世界

创建游戏的第一步是使用我们现有的资源创建世界。我们将从 info.plist 创建每个关卡，这样我们就可以加载任意数量的关卡。通过将关卡数据存储在 info.plist 中，我们无需更改任何代码即可为游戏创建新关卡。info.plist 实际上只是一个巨大的字典，你可以在不更改任何代码的情况下对其进行编辑。你可以在代码中使用 NSBundle 来访问它。

## 创建关卡

通过点击 info.plist 打开它。plist 编辑器将出现，你可以通过在列表下方的空白处右键单击并单击“添加行”来为关卡添加新行（参见图 10.1）。

![](img/52b52307303d327153a75a69627fcdfc_167_0.png)

你可以将新行命名为 Levels，并将 Type 设置为 Array。此时，你的关卡数组中将有 0 个项。每个关卡将是数组的一个元素，因此向你的 Levels 添加一个新关卡。最简单的方法是展开 Levels（单击其左侧的箭头并单击加号按钮），这将向数组添加一个新元素（参见图 10.2）。

| Levels | 数组 | (1 项) |
|---|---|---|
| 项 0 | 字符串 | |

图 10.2 向你的 Levels 行添加新关卡

然后应将此项 0 也设置为数组，因为它将包含关卡的主行。你可以向关卡添加大约十行。每行都将是一个字符串。我们将使用不同的字符来表示游戏中的不同方块。我们将使用“d”表示钻石，“1”表示常规边界方块，“0”表示空空间，“b”表示坏人，“h”表示英雄。每个关卡中应只有 1 个“h”。你可以在图 10.3 中看到我设计的关卡外观。

| Levels | 数组 | (1 项) |
|---|---|---|
| ▼ 项 0 | 数组 | (10 项) |
| 项 0 | 字符串 | 111111111111 |
| 项 1 | 字符串 | 100d00000d001 |
| 项 2 | 字符串 | 1000000000001 |
| 项 3 | 字符串 | 1000000b00001 |
| 项 4 | 字符串 | 1000000000001 |
| 项 5 | 字符串 | 100d000000001 |
| 项 6 | 字符串 | 1000000000001 |
| 项 7 | 字符串 | 1000000000d01 |
| 项 8 | 字符串 | 10000000000h01 |
| 项 9 | 字符串 | 111111111111 |

图 10.3 包含十行的关卡

这样一来，英雄将在边界处停止，并在收集钻石的同时被坏人追赶。图 10.4 显示了我们将要制作的最终游戏的截图。

![](img/52b52307303d327153a75a69627fcdfc_169_0.png)

### 图 10.4 最终游戏

该游戏将包含 50 个节点，并且仍能以每秒 60 帧的流畅速度运行。

每次需要新关卡时，都可以直接将其添加到 `info.plist` 中的关卡数组里。这有多简单？

## 在代码中创建世界

对于我们的游戏，我们希望将代码组织得比将所有代码都塞进 `GameScene.swift` 要好一些。我们希望文件能为我们承担一些繁重的工作，因此我们整理了一些文件来提供帮助。创建以下文件：

- Tile.swift
- GameManager.swift
- GameHelpers.swift
- Hero.swift
- Ghost.swift
- Diamond.swift

所有这些文件都准备好可以编写内容后，我们就可以开始编写代码了。

我们的 `GameManager` 将跟踪所有角色和方块，并借助 `GameHelper` 实现。`GameHelper` 类将包含一些方法，帮助我们完成一些原本比较棘手的事情，例如检查谁与谁发生了碰撞。例如，如果坏人与英雄发生碰撞，则游戏结束。但是，如果英雄与钻石发生碰撞，我们会收集它并获得一分。坏人不应该与钻石发生碰撞，但也不应该能跑出关卡。让我们先编写 GameManager 类。

我们需要做的第一件事是为 GameManager 类创建一个骨架类：

单击此处查看代码图像

```swift
import Foundation
import SpriteKit
public class GameManager {
    var currentLevel = 0
    var maxLevel = 0
    var levels = [[String]]()
    var tiles = [SKSpriteNode]()
    var main:SKScene!
    init(main:SKScene) {
        self.main = main
        loadLevelData()
    }
    private func loadLevelData() {
        levels =
        NSBundle.mainBundle().objectForInfoDictionaryKey("Levels") as!
        [[String]]
        maxLevel = levels.count
        load(levelNumber: 0)
    }
}
```

这段代码为我们的 GameManager 提供了一些基本功能，但尚未完成。让我们来看看它的作用。

我们的 GameManager 类首先要做的是定义一些重要变量。currentLevel 将跟踪用户当前所在的关卡。maxLevel 将跟踪 info.plist 中总共有多少个关卡。这样我们就不会将用户推进到不存在的关卡。此外，当用户通关最后一关时，她就完全通关了。

在 levels 中，我们完整地存储关卡数据数组。如果你的关卡数据非常大，你可能希望一次只将一个关卡加载到游戏内存中。在 info.plist 中，Levels 是字符串数组的数组，因此我们将 levels 变量设置为相同的类型：[[String]]，即字符串数组的数组。

我们创建一个初始化方法，它接受一个参数，即我们将添加角色的场景。通过保留对主游戏场景的引用，我们可以从这个类向场景中添加内容。然后我们调用一个名为 loadLevelData 的方法。

在 loadLevelData 中，我们从 info.plist 获取数据并将其加载到 levels 变量中，以便随后将关卡数据解析到游戏中。这样一来，我们可以随时更改 info.plist 并更改整个游戏。

我们调用 load 方法并告诉它要加载哪个关卡。我们还没有编写这个方法，所以让我们来编写它。在 GameManager.swift 的 GameManager 类中，添加以下代码来加载请求的关卡。

对于全局变量，在 GameManager 类顶部添加以下全局变量：

单击此处查看代码图像

```swift
var tileSize = CGSize(width: 70, height: 70)
var tileAtlas = SKTextureAtlas(named: "tiles")
var ghosts = [Ghost]()
var diamonds = [Diamond]()
var hero:Hero!
```

我们还没有定义所有这些类，因此让我们为每个类定义一个骨架类。

让我们先创建 Tile.swift 的代码。打开 Tile.swift 并添加以下骨架代码：

```swift
import Foundation
import SpriteKit

class Tile:SKSpriteNode {
}
```

我们稍后会向这个类添加更多代码。Tile 类将用于屏幕周围的任何常规方块。我希望在家里铺瓷砖也能这么简单！

接下来，让我们创建角色和对象，从我们的英雄开始：Hero.swift。打开 Hero.swift 文件并添加以下代码：

```swift
import Foundation
import SpriteKit

class Hero:SKSpriteNode {
}
```

我们将使用这个类来保存我们的英雄。我们稍后需要为 Hero 类添加更多代码，但这可以让我们入门。

接下来，让我们为 Ghost 类添加一些代码。打开 Ghost.swift 并添加以下代码：

```swift
import Foundation
import SpriteKit

class Ghost:SKSpriteNode {
}
```

这将处理我们坏人在单个关卡中的移动。

最后，让我们为钻石类添加一些代码。打开 Diamond.swift 并添加以下代码：

```swift
import Foundation
import SpriteKit

class Diamond:SKSpriteNode {
}
```

钻石、幽灵、英雄和方块类都继承自 SKSpriteNode。通过这种设置，我们可以将图像附加到节点上。换句话说，我们希望在节点上有一个带有幽灵实际图片的幽灵节点。然后我们可以对节点进行动画处理。我们将使用纹理图集来存储图像，因为这将显著提高应用程序的性能。你可以使用纹理图集来存储以后使用的图像，并轻松为其制作动画。我们现在不需要为任何图像制作动画，因此只需将它们存储起来以供我们的精灵使用。

我们在纹理图集中有四张图像。我们有常规方块、幽灵、钻石和英雄（参见图 10.5）。你可以在此处找到所有图像的文件：

http://imgur.com/a/SFT18

![](img/52b52307303d327153a75a69627fcdfc_172_0.png)

### 图 10.5 常规方块、幽灵、钻石和英雄

如果你是从 Imgur 获取的文件，这些文件具有这些默认名称。要将这些精灵添加为纹理图集，请打开 Assets.xcassets。在“AppIcon”和“Spaceship”下方右键单击。单击“新建精灵图集”（参见图 10.6）。

![](img/52b52307303d327153a75a69627fcdfc_172_1.png)

### 图 10.6 新建精灵图集

将新文件夹从 Sprites 重命名为 tiles。然后重命名每个方块，以便我们可以轻松
