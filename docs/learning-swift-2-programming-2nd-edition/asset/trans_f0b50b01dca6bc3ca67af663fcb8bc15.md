

### 让幽灵追逐英雄

要让幽灵追逐英雄，我们只需给他设置一个计时器。他会不时尝试移动到英雄所在的位置。他尝试追逐英雄的频率可以根据用户在游戏中的进度进行更改。

让我们先编写一个方法来让幽灵移向英雄，然后我们将在计时器上移动幽灵。我们可以用两行代码将幽灵移动到英雄位置。第一行代码是移除幽灵当前正在执行的所有现有操作。第二行代码将把幽灵移动到英雄的位置。将此代码添加到你的 Ghost 类中：

点击此处查看代码图片

```swift
private func moveGhostToHero(heroPosition:CGPoint) {
    removeAllActions()
    runAction(SKAction.moveTo(heroPosition, duration: 1.5))
}
```

我们让幽灵以特定持续时间运行，因为我认为让幽灵以不同速度运行很酷。当幽灵移动设置为持续时间时，幽灵将根据他与英雄之间的距离以不同速度移动。

下一步是在特定时间间隔内移动幽灵。他应该每隔 n 秒为你跑一次。让我们向我们的 Ghost 类添加两个全局变量：

点击此处查看代码图片

```swift
var lastUpdate = CFTimeInterval()
var moveInterval = 0.5
```

lastUpdate 将是幽灵上次为英雄跑动的时间。moveInterval 将是幽灵为英雄跑动的频率。数字越高，幽灵冲向英雄的频率就越低。接下来，我们想编写一个在游戏每一帧运行并决定何时进入攻击模式的方法。将以下代码添加到你的 Ghost 类中：

点击此处查看代码图片

```swift
public func update(currentTime:CFTimeInterval, heroPosition:CGPoint) {
    let now = NSDate.timeIntervalSinceReferenceDate()
    let sinceLastUpdate = now - lastUpdate
    if sinceLastUpdate > moveInterval {
        lastUpdate = now
        moveGhostToHero(heroPosition)
    }
}
```

我们通过使用 timeIntervalSinceReferenceDate() 获取当前时间戳。该方法获取自 2001 年 1 月 1 日凌晨 12:00 以来经过的秒数。那个特定的日期并不重要；重要的是自那个日期以来已经过了 x 秒，并且你需要那个日期保持不变。通过从 lastUpdate 减去 now，我们了解自 lastUpdate 以来经过了多少时间。如果该时间大于我们 moveInterval 的阈值，我们将把 lastUpdate 设置为 now，并使用我们刚刚编写的移动幽灵方法来移动幽灵。

我们几乎准备好让幽灵移动了。我们只需要确保这个 update 方法在每一帧都被调用。我们怎么做呢？让我们在 GameManager 中创建一个 update 方法来更新幽灵。将此代码添加到你的 GameManager：

点击此处查看代码图片

```swift
public func update(currentTime: CFTimeInterval) {
	updateGhosts(currentTime)
}
```

我们的 GameManager 的 update 方法显然可以包含更多代码，如果你决定为这个游戏添加功能，但目前它只会调用一个方法来更新我们所有的幽灵（尽管目前只有一个）。让我们编写那个 updateGhosts() 方法。将以下代码添加到你的 GameManager：

点击此处查看代码图片

```swift
private func updateGhosts(currentTime:CFTimeInterval) {
	for ghost in ghosts {
		ghost.update(currentTime, heroPosition: hero.position)
	}
}
```

这段代码只是对每个存在的幽灵调用幽灵更新方法。这里没什么大不了的，只是遍历每一个幽灵。

我们的 GameManager 将如何更新？我们需要从 GameScene 调用 GameManager 上的 update。在你的 GameScene 中，有一个内置的 update 方法会在不需要你做任何工作的情况下自动调用。让我们更新 GameScene 中的那个 update 方法。将以下代码添加到你的 GameScene：

点击此处查看代码图片

```swift
override func update(currentTime: CFTimeInterval) {
	gameManager.update(currentTime)
}
```

这个方法所做的就是每一帧更新我们的 GameManager 类。如果你运行这段代码，你会看到你的幽灵在追逐英雄。游戏开始！

到此，我们的游戏已经可以运行了。英雄可以收集钻石，幽灵追逐英雄。我们可以检测游戏中任何两个对象之间的碰撞。将其变成一个适合 App Store 的完整游戏的其余工作由你来完成。制作一个记分板，这样当用户收集钻石时，分数就会增加。制作一个功能，当用户收集所有钻石且没有被击中时，用户将进入下一个用户定义的关卡。制作多个幽灵追逐英雄。感谢你从本章学到的一切，我建议作为练习的所有代码都相当容易实现。

### 总结

在本章中，你学习了如何制作一个基本的 SpriteKit 游戏。你学习了在屏幕上移动精灵的最佳方法。你学习了如何使用纹理图集来制作运行流畅且具有精美资源的游戏。你学习了在游戏中检测碰撞的最佳方法，即使你没有以任何其他方式模拟物理。你还编写了一些有用的辅助函数，你无疑会在自己的游戏中使用它们来让生活更简单。

## 11. 使用物理制作游戏

SpriteKit 使制作基于物理的游戏比以往任何时候都更容易。在本章中，我们将创建自己的基于物理的游戏，不需要任何额外的数学知识。SpriteKit 将完成所有基于物理的动画，并处理在 Swift 中制作完全功能游戏所需的一切。我们将制作一个类似 Peggle 的游戏。你放下一个球，它会击中其他球，它击中的每个球都会在球到达底部的旅程结束时被移除。这个游戏将成为你想要制作的任何其他掉球游戏的基础。在制作这个简单游戏的过程中，你将了解如何将这个游戏进一步推进并制作你自己的游戏。我们将再次介绍碰撞检测，但这次我们会深入探讨。我们将介绍物理引擎以及如何将基本物理属性应用于精灵，以使它们做你想要的任何事情。让我们开始吧。

在本章中，我们将涵盖大量材料，并且我们将以稍快的速度前进，以免重复我们在其他章节中学到的内容。如果你还没有阅读关于 SpriteKit 的前两章（第 5 章和第 10 章），你可能想先读一下。

### 制作基于物理的游戏

在 SpriteKit 中制作基于物理的游戏与制作非基于物理的游戏的过程相同。事实上，我们一直在 SpriteKit 中制作的游戏已经是基于物理的游戏，因为我们使用了内置的碰撞检测。我们唯一没有利用的是重力（以及因此而来的许多其他物理属性）。要开始，让我们看看我们将要制作的游戏（参见图 11.1）。

![](img/52b52307303d327153a75a69627fcdfc_187_0.png)

图 11.1 我们的基于物理的游戏

在这个游戏中，球从顶部掉落并击中其他球。当球到达底部时，游戏会移除你击中的所有球。如果出于某种原因球卡住了，游戏会移除你击中的球并继续进行。让我们开始吧。

### 创建项目

要创建这个项目，打开 Xcode 并选择 文件，新建，项目。选择 游戏 模板并点击 下一步。为项目命名；我选择了 Bouncy Balls。确保语言设置为 Swift，游戏技术设置为 SpriteKit，设备选项设置为 通用，然后点击 下一步。

Xcode 会要求你将游戏保存在某个位置。选择一个位置并点击 创建。你将看到与之前相同的 SpriteKit 文件。你首先要做的是将这个游戏设置为横向游戏。默认情况下，你应该在项目页面上，在 常规 选项卡上，并且你应该看到 部署信息。如果没有，在文件资源管理器中选择项目名称并选择 常规 选项卡，然后在 部署信息 下查看。

在 部署信息 下，取消选择 竖屏，并确保 左横屏 和 右横屏 已被选中。

下一步是擦除所有默认游戏代码。打开 GameScene.swift 然后擦除所有代码并使其看起来像这样：

点击此处查看代码图片

```swift
class GameScene: SKScene {
override func didMoveToView(view: SKView) {
}
override func touchesBegan(touches: Set<UITouch>, withEvent event: UIEvent?) {
}
override func update(currentTime: CFTimeInterval) {
}
}
```

恭喜——你现在有一个漂亮的空白游戏。将背景改为白色并将这个应用直接上架到 App Store 并标记为“手电筒”。我开玩笑的——别这么做，那很丢脸，我们可以做得好得多。

### 添加资源

这个游戏将有四幅精美绘制并手工签名的 .png 文件。让我们直接获取这些资源并将它们放入资源库。你可以在 http://imgur.com/a/14XCS 获取这些资源。

将这些资源添加到资源库中，就像你在之前的章节中所做的那样。你可以从 xcassets 库中删除飞船。

你的资源库应该看起来像我的（参见图 11.2）。

