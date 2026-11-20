
```swift
public func touchDownAt(location location:CGPoint) {
    hero.moveTo(location: location)
}
```

```swift
override func touchesBegan(touches: Set<UITouch>, withEvent event: UIEvent?) {
    if let touch = touches.first {
        gameManager.touchDownAt(location: touch.locationInNode(self))
    }
}
```

```swift
public func heroHitDiamond(diamond:Diamond) {
    hero.cancelMove()
    diamond.removeFromParent()
    diamonds.removeAtIndex(diamonds.indexOf(diamond)!)
    if diamonds.count == 0 {
        print("win level")
    }
}
```

```swift
private func moveGhostToHero(heroPosition:CGPoint) {
    removeAllActions()
    runAction(SKAction.moveTo(heroPosition, duration: 1.5))
}
```

```swift
var lastUpdate = CFTimeInterval()
var moveInterval = 0.5
```

```swift
public func update(currentTime:CFTimeInterval, heroPosition:CGPoint) {
    let now = NSDate.timeIntervalsSinceReferenceDate()
    let sinceLastUpdate = now - lastUpdate
    if sinceLastUpdate > moveInterval {
        lastUpdate = now
        moveGhostToHero(heroPosition)
    }
}
```

```swift
public func update(currentTime: CFTimeInterval) {
    updateGhosts(currentTime)
}
```

```swift
private func updateGhosts(currentTime:CFTimeInterval) {
    for ghost in ghosts {
        ghost.update(currentTime, heroPosition: hero.position)
    }
}
```

```swift
override func update(currentTime: CFTimeInterval) {
    gameManager.update(currentTime)
}
```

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

```swift
struct Collider {
    static let HERO:UInt32 = 0x1 << 1
    static let BALL:UInt32 = 0x1 << 2
    static let CAGE:UInt32 = 0x1 << 3
}
```

```swift
import SpriteKit

public class Ball: SKSpriteNode {
    public var type:Int = 0
    public var hit = false
    init(type:Int) {
        self.type = type
        let texture = SKTexture(imageNamed: "ball_\(type)")
        super.init(texture: texture,
        color: SKColor.clearColor(), size: texture.size())
        physicsBody = SKPhysicsBody(circleOfRadius: texture.size().width/2)
        physicsBody?.dynamic = false
        physicsBody?.categoryBitMask = Collider.BALL
        physicsBody?.collisionBitMask = Collider.HERO
        physicsBody?.contactTestBitMask = Collider.HERO
    }

    public required init?(coder aDecoder: NSCoder) {
        fatalError("init(coder:) has not been implemented")
    }
}
```

```swift
public var balls = [Ball]()
private var levels = [[String]]()
private var mainBall:SKSpriteNode!
public var currentLevel = 0
```

```swift
init() {
    levels = NSBundle
        .mainBundle()
        .objectForInfoDictionaryKey("Levels") as! [[String]]
}
```

```swift
public func loadLevel(scene:SKScene) {
    if levels.count == currentLevel {
        print("You win the game")
    }

    let spaceBetween:CGFloat = 1.5

    //next lines are to get the ball in the center X
    let ballsPerRow = levels[0][0].characters.split{$0 == ","}.map(String.init).count
    let tempBall = Ball(type: 1)
    let ballsWidth = CGFloat(ballsPerRow) * (tempBall.size.width * spaceBetween)
    let toCenterPaddingX =
    (scene.size.width - ballsWidth) / 2 + tempBall.size.width

    let ballsHeight = CGFloat(levels[currentLevel].count)
    * (tempBall.size.height * spaceBetween)
    let toCenterPaddingY =
    ((scene.size.height - ballsHeight) / 2)
    + tempBall.size.height

    for (i, row) in levels[currentLevel].enumerate() {
        let ballList = row.characters.split{$0 == ","}.map(String.init)
        for (j, ball) in ballList.enumerate() {
            let ballSprite = Ball(type: 1)
            if ball == "0" {
                continue
            }

            if ball != "1" {
                ballSprite.runAction(SKAction.setTexture(SKTexture(imageNamed:
                "ball_\(ball)")))
            }
            ballSprite.position =
            CGPoint(x: toCenterPaddingX
            + (CGFloat(j) * ballSprite.size.width * spaceBetween),
            y: toCenterPaddingY
            + (CGFloat(i) * ballSprite.size.height * spaceBetween))
            balls.append(ballSprite)
        }
    }
}
```

```swift
let ballsPerRow = levels[0][0].characters.split{$0 == ","}.map(String.init).count
```

```swift
[0,0,0,1,1,2,2,2,2,2,1,1,0,0,0]
// a real array, not just a textual representation of one.
```

```swift
[0,0,0,1,1,2,2,2,2,2,1,1,0,0,0]
```

```swift
for (j, ball) in ballList.enumerate() {
```

```swift
public func addLevelTo(scene scene:SKNode) {
    for ball in balls {
        scene.addChild(ball)
    }
}
```

```swift
let ballManager = BallManager()

override func didMoveToView(view: SKView) {
    backgroundColor = SKColor.grayColor()
    ballManager.loadLevel(self)
    ballManager.addLevelTo(scene: self)
}
```

```swift
public func dropMainBall(onScene scene:SKScene, atLocation:CGPoint) {
    if mainBall != nil {
        return
    }
    mainBall = SKSpriteNode(imageNamed: "ball_main")
    mainBall.physicsBody = SKPhysicsBody(circleOfRadius:
    mainBall.size.width/2)
    mainBall.position = atLocation
    mainBall.physicsBody?.restitution = 1
    mainBall.physicsBody?.angularVelocity = 0.1
    mainBall.physicsBody?.categoryBitMask = Collider.HERO
    mainBall.physicsBody?.collisionBitMask = Collider.BALL |
    Collider.CAGE
    mainBall.physicsBody?.contactTestBitMask = Collider.BALL |
    Collider.CAGE
    scene.addChild(mainBall)
}
```

```swift
override func touchesBegan(touches: Set<UITouch>, withEvent event: UIEvent?) {
    if let touch = touches.first {
        ballManager.dropMainBall(onScene: self, atLocation:
        CGPoint(x: touch.locationInNode(self).x,
        y: CGRectGetMaxY(frame) - 100))
    }
}
```

```swift
func addCage() {
    let physicsBody = SKPhysicsBody (edgeLoopFromRect: self.frame)
    self.physicsBody = physicsBody
    self.physicsBody?.categoryBitMask = Collider.CAGE
}
```

```swift
override func didMoveToView(view: SKView) {
    physicsWorld.contactDelegate = self
    backgroundColor = SKColor.grayColor()
    addCage()
    ballManager.loadLevel(self)
    ballManager.addLevelTo(scene: self)
}
```

```swift
class GameScene: SKScene, SKPhysicsContactDelegate {
```

```swift
override func didMoveToView(view: SKView) {
    physicsWorld.contactDelegate = self
    backgroundColor = SKColor.grayColor()
    ...
}
```

```swift
func didBeginContact(contact: SKPhysicsContact) {
    // hit the bottom
    if contact.bodyA.categoryBitMask == Collider.CAGE ||
        contact.bodyB.categoryBitMask == Collider.CAGE {
        ballManager.removeHitBalls()
        if ballManager.isGameOver() {
            ballManager.currentLevel++
            ballManager.loadLevel(self)
            ballManager.addLevelTo(scene: self)
        }
    }
}
```

```swift
func didBeginContact(contact: SKPhysicsContact) {
    if contact.bodyA.categoryBitMask == Collider.BALL {
        ballManager.ballHit(contact.bodyA.node as! Ball)
    } else if contact.bodyB.categoryBitMask == Collider.BALL {
        ballManager.ballHit(contact.bodyB.node as! Ball)
    }
}

// hit the bottom
if contact.bodyA.categoryBitMask == Collider.CAGE ||
...
```
