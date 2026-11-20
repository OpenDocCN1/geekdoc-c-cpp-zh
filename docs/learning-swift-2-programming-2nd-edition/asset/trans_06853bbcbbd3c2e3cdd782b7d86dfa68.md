

ballManager.dropMainBall
(onScene: self, atLocation:
CGPoint(x: touch.locationInNode(self).x,
y: CGRectGetMaxY(frame) - 100))
}
}

对于 touchesBegan，我们在用户点击屏幕时进行测试。当用户点击屏幕时，我们确保有一个触摸可供测试，如果有，则调用 ballManager.dropMainBall。对于该方法，我们传入用户手指的 x 位置以及屏幕顶部上方的 y 位置。这样 y 位置始终相同，而 x 位置就是用户点击的位置。此时你可以运行游戏，但你会发现，虽然你可以掉落球，但只能掉落一次，然后它就永远消失了。虽然这确实是一个非常有趣的游戏，但它不太有趣。我们需要做的是在球落下时接住它，将其从屏幕上移除并将其设置为 nil，以便我们可以再次掉落球。

## 创建笼子

我们需要做的就是确保球不会退出屏幕并飞出我们的控制范围。为此，我们将在场景周围构建一个笼子。这很简单。我们只需要知道场景的大小，就可以开始了。让我们编写一个名为 addCage() 的方法，它会在屏幕周围添加一个边界，以便在球落下时将其困住。将以下代码添加到你的 GameScene 类中：

![](img/52b52307303d327153a75a69627fcdfc_198_0.png)

```
func addCage() {
let physicsBody = SKPhysicsBody(edgeLoopFromRect: self.frame)
self.physicsBody = physicsBody
self.physicsBody?.categoryBitMask = Collider.CAGE
}
```

要实现此方法，我们可以从 GameScene 类的 didMoveToView 方法中调用它。更新你的 GameScene 类中的 didMoveToView 方法，以添加对此方法的调用：

![](img/52b52307303d327153a75a69627fcdfc_198_1.png)

```
override func didMoveToView(view: SKView) {
physicsWorld.contactDelegate = self
backgroundColor = SKColor.grayColor()
addCage()
ballManager.loadLevel(self)
ballManager.addLevelTo(scene: self)
}
```

现在我们的球不会飞向宇宙；它将被限制在这个世界的边界内。如果你运行此代码，你会看到球击中屏幕底部并反弹。球被游戏的边界困住，这很棒，但并不能为我们提供一个完整的解决方案。如果球击中笼子后就消失了，那该多好啊，这样当我们再次点击屏幕时，它就可以再次从天空落下了？让我们试一下。为了让球在击中笼子时消失，我们必须检测主球与笼子的碰撞。我们必须设置碰撞检测。我们以前做过，所以现在你是个专家了。设置碰撞检测的第一步是让你的 GameScene 采用 SKPhysicsContactDelegate 协议。更新你的 GameScene.swift 中的类声明，以包含代理：

点击此处查看代码图像

```
class GameScene: SKScene, SKPhysicsContactDelegate {
```

现在我们的游戏几乎准备好进行碰撞检测了。唯一的其他步骤是告诉我们的物理世界，当发生碰撞时，我们希望接收通知。为了接收通知，我们需要将我们的 GameScene 类设置为 SKPhysicsContactDelegate 的代理。让我们试一下。更新你的 GameScene 的 didMoveToView 方法：

点击此处查看代码图像

```
override func didMoveToView(view: SKView) {
    physicsWorld.contactDelegate = self
    backgroundColor = SKColor.grayColor()
    ...
```

现在我们的类已准备好在发生碰撞时接收通知。当对象（物理体）发生碰撞时，代理会调用几个方法。首先它会调用 didBeginContact，因此我们需要将其添加到我们的 GameScene 类中：

点击此处查看代码图像

```
func didBeginContact(contact: SKPhysicsContact) {
    // hit the bottom
    if contact.bodyA.categoryBitMask == Collider.CAGE ||
    contact.bodyB.categoryBitMask == Collider.CAGE {
    contact.bodyB.removeHits()
    if ballManager.isGameOver() {
    ballManager.currentLevel++
    ballManager.loadLevel(self)
    ballManager.addLevelTo(scene: self)
    }
    }
}
```

在此方法中，我们检测主球是否击中了笼子。由于游戏中唯一的动态体是主球，我们不需要检查它。这将工作得很好，但我们缺少几个方法。我们需要在球管理器中编写一个方法来移除被击中的球，并编写一个方法来检查我们是否可以进入下一级（isGameOver()）。

请注意，如果所有球都消失且 isGameOver 返回 true，我们会自动加载下一级。下一级会自动出现在屏幕上。

唯一的问题是，我们没有检测主球是否击中了游戏中的某个球。在做其他任何事情之前，我们需要检查主球是否击中了某个普通球。让我们更新我们的 didBeginContact 方法，以包含对主球击中普通球的检查：

点击此处查看代码图像

```
func didBeginContact(contact: SKPhysicsContact) {
    if contact.bodyA.categoryBitMask == Collider.BALL {
    ballManager.ballHit(contact.bodyA.node as! Ball)
    } else if contact.bodyB.categoryBitMask == Collider.BALL {
    ballManager.ballHit(contact.bodyB.node as! Ball)
    }
    // hit the bottom
    if contact.bodyA.categoryBitMask == Collider.CAGE ||
    ...
}
```

现在，如果玩家的主球击中了普通静态球或笼子，我们会收到通知。我们需要编写一个方法，在主球击中普通静态球时执行某些操作。你可以在代码中看到，我们调用了一个尚未编写的方法：ballManager.ballHit。让我们编写该方法。你可以看到，该方法将 Ball 作为参数，并且要将参数转换为 Ball 类型，我们使用 as!。来自接触的节点是 SKNode，但我们真正需要的是 Ball。Ball 通过 SKSpriteNode 是 SKNode 的后代，所以这应该工作良好。Ball 继承自 SKSpriteNode，而 SKSpriteNode 继承自 SKNode。

让我们打开 BallManager.swift 并编写 ballHit 方法：

![](img/52b52307303d327153a75a69627fcdfc_200_0.png)

```
public func ballHit(ball: Ball) {
    if ball.hit {
        return
    }
    ball.hit = true
    ball.runAction(SKAction.fadeAlphaTo(0.1, duration: 0.3))
}
```

请记住，Ball 类有一个 hit 属性。当球被击中时，我们想确保它没有被击中过。我们不希望发生奇怪的事情，所以如果球已经被击中，我们对该方法提供的任何内容都不感兴趣，并直接返回。为了将球标记为已击中，我们通过降低 alpha（不透明度）来使其变暗。我们使用 SKAction 在 0.3 秒内降低 alpha 值。我们还将球标记为已击中，以便在球到达屏幕底部后可以将其移除，并且在需要移除之前我们不会再处理这个球。

此方法将很好地将球标记为准备移除。我们现在可以编写方法，在主球击中笼子底部后移除球。

让我们打开球管理器并编写移除已击中球的方法。这里需要一点技巧，才能正确移除球而不会出现大错误。当你在遍历数组的同时从数组中移除项目时，必须小心不要搞乱数组的索引。通常这是通过反向遍历数组来实现的。

![](img/52b52307303d327153a75a69627fcdfc_200_1.png)

```
public func removeHitBalls(removeMainBall: Bool = true) {
    for (i, ball) in balls.enumerate().reverse() {
        if ball.hit {
            ball.hit = false
            ball.removeFromParent()
            balls.removeAtIndex(i)
        }
    }
    if mainBall != nil && removeMainBall {
        mainBall.removeFromParent()
        mainBall = nil
    }
}
```

此方法很简单，它所做的就是将已击中的球从场景中移除，并将其从 balls 数组中移除。由于 `enumerate()` 允许我们在遍历时获取索引和元素，我们可以完美地移除特定索引处的项目。但是，如果我们在遍历时移除某个索引处的项目，这会搞乱整个索引，因此我们需要反向遍历。我们可以使用 `reverse()` 来实现这一点。`reverse()` 会反转数组，并且由于 `enumerate` 返回一个序列类型，我们也可以对其进行反转。从此，我们可以使用索引将球从场景中移除并将其从数组中移除。这是安全的，因为我们是反向遍历的。

该方法的后半部分（移除 `mainBall`）会将主球从屏幕上移除，因为它击中了笼子底部。它还将 `mainBall` 标记为 `nil`，以便当用户再次点击屏幕时，我们可以发射一个新球。

在这两个方法就位后，如果我们回到 `GameScene` 类，我们会发现仍然有一个错误，因为我们缺少 `isGameOver()` 方法。让我们回到我们的 `BallManager` 类并编写该方法。在这个游戏中，判断是否可以进入下一级非常简单，只需 `balls` 数组中没有球剩余即可。将以下代码添加到你的 `BallManager` 类中：

点击此处查看代码图像

```
public func isGameOver() -> Bool {
    if balls.count == 0 {
        return true
    }
    return false
}
```

这段代码再次非常简单。如果 `balls` 数组中没有球剩余，我们返回 `true`，否则返回 `false`。

## 本节我们做了什么？

我们添加了碰撞检测测试。我们查找了被击中的球，并使其看起来模糊以将其标记为已击中。我们在场景周围制作了一个笼子，以防止丢失球。当主球击中屏幕底部时，我们将其移除以便进行下一轮。

此时，你应该能够运行代码，游戏几乎完成了。当你掉落球时，它会击中其他球，这些球会被标记为待移除；当主球击中笼子的底部或侧面时，主球会被移除，你可以再进行一轮。你可能遇到了一个小问题。让我用一张图片来说明（参见图 11.6）。

