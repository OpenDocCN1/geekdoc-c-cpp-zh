

```swift
let ballsWidth = CGFloat(ballsPerRow) * (tempBall.size.width * spaceBetween)
let toCenterPaddingX = ((scene.size.width - ballsWidth) / 2) + tempBall.size.width

let ballsHeight = CGFloat(levels[currentLevel].count) * (tempBall.size.height * spaceBetween)
let toCenterPaddingY = ((scene.size.height - ballsHeight) / 2) + tempBall.size.height

for (i, row) in levels[currentLevel].enumerate() {
    let ballList = row.characters.split{$0 == ","}.map(String.init)
    for (j, ball) in ballList.enumerate() {
        let ballSprite = Ball(type: 1)
        if ball == "0" {
            continue
        }

        if ball != "1" {
            ballSprite.runAction(SKAction.setTexture(SKTexture(imageNamed: "ball_\(ball)")))
        }
        ballSprite.position = CGPoint(x: toCenterPaddingX + CGFloat(j) * ballSprite.size.width * spaceBetween, y: toCenterPaddingY + CGFloat(i) * ballSprite.size.height * spaceBetween)
        balls.append(ballSprite)
    }
}
```

这个关卡加载器首先要做的就是获取一个参数。这个参数就是我们要把所有球添加到的场景。

我们编写一个if语句，说明如果info.plist中存储的关卡数量与我们当前所在的关卡相同，你就赢得了游戏。

下一行我们定义一个变量spaceBetween，它将是一个CGFloat，因为SpriteKit中定义的大多数数字都是CGFloat。这个变量定义了每个球之间的间距。随意尝试这个数字。

下一行更像是一段神奇的咒语：

单击此处查看代码图像

```swift
let ballsPerRow = levels[0][0].characters.split{$0 == ","}.map(String.init).count
```

我们想要获取每行将使用的球的数量。levels[0][0]是levels数组中的第一个项目。我们正在获取第一关的第一行。接下来我们想要做的是用逗号（", "）拆分该字符串行。为此，我们需要一个字符数组。我们可以通过使用characters来获取该数组。该属性不是数组，而是一个类数组结构。然后我们使用split方法以某种方式拆分这个字符列表。我们将一个闭包传递给此方法。这个闭包匹配逗号。当字符是逗号时，它将返回true。当我们使用map并传递String.init时，我们将得到一个由逗号分隔的字符数组。所以如果该行是
0,0,0,1,1,2,2,2,2,2,1,1,0,0,0

那么此方法将返回这些字符的数组：

```
[0,0,0,1,1,2,2,2,2,2,1,1,0,0,0]
// a real array, not just a textual representation of one.
```

最后，在末尾我们有该数组的计数。

那么那行神奇的代码到底做什么？它计算第一关第一行中的字符数量，以便我们知道要循环多少个球。

下一行存储一个临时球，以便我们在循环关卡时可以重用该变量。存储一个以后可以重用的球是件好事。

下一行通过取每行球的数量，将其乘以一个球的宽度，再乘以每个球之间的间距来获取ballWidth。

当我们遍历每个球时，需要给球添加一个初始填充，以使整个关卡居中。要获取中心X填充，可以获取整个场景的宽度并减去所有球的总宽度。然后我们将其除以2（参见图11.4）。

(Scene Width - Ball Area Width) / 2

![](img/52b52307303d327153a75a69627fcdfc_194_0.png)

图11.4 获取中心X填充

对于球区域高度和Y填充，我们进行非常相似的计算，只是针对高度和Y轴。

现在是循环的时候了。要获取我们的行和列，我们需要进行嵌套循环。我们的第一个循环将遍历此关卡行列表中的每一行。我们使用数组的enumerate方法，因为它使我们能够同时获取当前项的索引和当前项本身。

下一行我们以之前描述的同样方式获取球列表，但这次我们不需要数组的计数，而需要数组本身。这将返回球数组，类似于这样：

```
[0, 0, 0, 1, 1, 2, 2, 2, 2, 2, 1, 1, 0, 0, 0]
```

然后我们可以遍历当前行的每个球：

```swift
for (j, ball) in ballList.enumerate() {
```

对于球列表中的每个球，我们想要球本身（ball）和球的索引（j）。

下一步是创建一个球，默认情况下我们将向其添加ball_1的纹理。如果需要，我们可以更改纹理。

如果当前球是0，我们只想继续，因为0是一个空白空间。

现在我们有一个带有1纹理的球。我们对其进行测试，如果这个球不等于1，我们需要更改球的纹理。

要更改精灵的纹理，我们需要使用SKAction。具体来说，我们可以使用SKAction.setTexture并传入一个纹理。现在我们有一个带有正确纹理的球；剩下要做的就是将球正确地定位在屏幕上。我们知道这个球应该放在哪里，因为我们有X填充和Y填充，这样球组就会完美地居中于屏幕上。

要将球定位在正确的位置，请记住i索引用于Y位置，j用于X位置。我们首先添加toCenterPaddingX，以便相对于球组将球放置在屏幕中心。要获取每个球占据的总空间，我们必须考虑ballSprite.size.width和spaceBetween。我们对X和Y都进行此计算，这样我们就应该有一个完美定位在屏幕上的球。

最后要做的是将球添加到这个球列表（balls数组）中。

现在，这个方法有趣的地方在于它实际上只是将一堆球添加到数组中。它花费大部分时间来定位元素和计算东西的宽度。它实际上没有将任何东西添加到场景中。让我们确保每个方法只做一件事。

要将球添加到场景中，我们应该创建一个单独的方法，所以让我们现在创建它。将此方法添加到你的BallManager类中：

```swift
public func addLevelTo(scene scene:SKNode) {
    for ball in balls {
        scene.addChild(ball)
    }
}
```

如你所见，这个方法简单直接。它遍历我们刚刚创建的球数组，并将它们添加到你传递给此方法的场景中。

现在我们准备好查看结果了。我们需要从GameScene类调用这两个方法，所以打开GameScene.swift。在GameScene.swift中更新你的GameScene类，添加BallManager类并用当前关卡初始化它。顺便，我们还会添加一个漂亮的灰色背景：

```swift
let ballManager = BallManager()

override func didMoveToView(view: SKView) {
    backgroundColor = SKColor.grayColor()
    ballManager.loadLevel(self)
    ballManager.addLevelTo(scene: self)
}
```

现在我们的球管理器已初始化，球应该已添加到这个场景中。我们创建了一个全局变量ballManager，以防我们需要为球管理器调用任何其他函数。当你运行游戏时，你应该看到你的关卡完美地布局并准备好进行游戏（参见图11.5）。唯一的问题是我们还没有编程主球，所以我们无法玩游戏。让我们接下来做这个。

![](img/52b52307303d327153a75a69627fcdfc_196_0.png)

图11.5 布局好的游戏

## 制作可玩的游戏

要使这个游戏好玩，我们需要一个可以玩的球。为此，我们可以从我们的`xcassets`库中使用我们的`ball_main`。在我们的`BallManager`中，我们已经有一个对`mainBall`的引用，但我们还没有将其分配给精灵。让我们创建一个方法，在特定坐标处将主球放置到场景中。将此添加到你的`BallManager`类中：

```swift
public func dropMainBall(onScene scene:SKScene, atLocation:CGPoint) {
    if mainBall != nil {
        return
    }
    mainBall = SKSpriteNode(imageNamed: "ball_main")
    mainBall.physicsBody = SKPhysicsBody(circleOfRadius: mainBall.size.width/2)
    mainBall.position = atLocation
    mainBall.physicsBody?.restitution = 1
    mainBall.physicsBody?.angularVelocity = 0.1
    mainBall.physicsBody?.categoryBitMask = Collider.HERO
    mainBall.physicsBody?.collisionBitMask = Collider.BALL | Collider.CAGE
    mainBall.physicsBody?.contactTestBitMask = Collider.BALL | Collider.CAGE
    scene.addChild(mainBall)
}
```

这里发生的事情非常简单，你以前见过。如果主球不是`nil`，我们`return`（中止方法），因为我们想一次只放置一个主球。

如果主球是`nil`，我们当前没有正在下落的主球。我们创建一个主球并给它`main_ball`的纹理。我们使用半径圆给它一个物理体，这将是纹理宽度的一半（因为半径是宽度的一半）。我们将主球定位在传递给方法的位置。我们添加一个恢复系数为1。恢复系数本质上是球的弹性。该数字将在0到1之间，1会产生一个非常有弹性的球。我注意到对于这类游戏，球越有弹性越好。我们还添加一个小角速度，这给球一点旋转。现在事情变得有趣了！

我们正常地添加一个类别位掩码作为`HERO`，因为这个球被认为与其他球不同。这是游戏用球。我们设置碰撞位掩码，表示这个英雄球应该与普通球和容器（也称为笼子）碰撞，而我们还没有创建笼子。我们还想测试英雄球是否击中普通球或笼子。最后，我们将球添加到场景中。

我们可以测试一下，但首先让我们向我们的`GameScene`类添加一些代码，以便当用户点击屏幕时我们会放下球。打开你的`GameScene`类并更新你的`touchesBegan`方法：

```swift
override func touchesBegan(touches: Set<UITouch>, withEvent event: UIEvent?)
{
    if let touch = touches.first {
```

