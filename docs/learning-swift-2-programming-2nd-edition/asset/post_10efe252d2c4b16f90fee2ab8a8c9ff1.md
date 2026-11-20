
```swift
func add(allItems: [T]) {
    items += allItems
}

func deDup() {
    var uniques = [T]()
    for t in items {
        if uniques.indexOf(t) == nil {
            uniques.append(t)
        }
    }
    items = uniques
}

func generate() -> IndexingGenerator<Array<T>> {
    return items.generate()
}

func indexOf(item:T) -> Int {
    for (index,t) in items.enumerate() {
        if t == item {
            return index
        }
    }
    return -1
}

var count:Int {
    return items.count
}
subscript(i: Int) -> T {
    return items[i]
}
}

func combineUnique<L1:Bucket, L2:Bucket
    where L1.SomeItem == L2.SomeItem, L1:Uniquable>(list1:L1,list2:L2) -> L1 {
    list1.add(list2.items)
    list1.deDup()
    return list1
}

var l = List<Int>()
l.add(1,2,3,4,5,4,4,4,5,6,7,7)
var l2 = List<Int>()
l2.add(1,2,3,4,5,4,4,4,5,6,7,7,8,9,10)
print(combineUnique(l,list2: l2).count)
for n in l {
    print(n) // 1,2,3,4,5,6,7,8,9,10
}
```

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
        [String][]
        maxLevel = levels.count
        load(levelNumber: 0)
    }
}
```

```swift
var tileSize = CGSize(width: 70, height: 70)
var tileAtlas = SKTextureAtlas(named: "tiles")
var ghosts = [Ghost]()
var diamonds = [Diamond]()
var hero:Hero!
```

```swift
private func load(levelNumber level:Int) {
// remove all the tiles first
main.removeAllChildren()

var reuseTile:SKSpriteNode!
var start = CGPoint(x: 0, y: 0)
start.x = ((CGFloat(String(levels[level][0]).characters.count) *
tileSize.width) / 2.0) * -1.0
start.y = ((CGFloat(levels[level].count) * tileSize.height) / 2.0) * -1.0
for (rowIndex, row) in levels[level].enumerate() {
    for (columnIndex, tile) in Array(row.characters).enumerate() {
        let thisTile = String(tile)
        let texture = tileAtlas.textureNamed("tile_\(thisTile)")
        switch thisTile {
        case "0":
        continue
        case "h":
        reuseTile = Hero(texture: texture, color:
        SKColor.clearColor(), size: texture.size())
        hero = reuseTile as! Hero
        case "b":
        reuseTile = Ghost(texture: texture, color:
        SKColor.clearColor(), size: texture.size())
        ghosts.append(reuseTile as! Ghost)
        case "d":
        reuseTile = Diamond(texture: texture, color:
        SKColor.clearColor(), size: texture.size())
        diamonds.append(reuseTile as! Diamond)
        default:
        reuseTile = Tile(texture: texture, color:
SKColor.clearColor(), size: texture.size())
tiles.append(reuseTile)
}
if thisTile == "0" {
continue
}

reuseTile.position = CGPoint(
x: start.x + CGFloat(columnIndex) * tileSize.width,
y: start.y + CGFloat(rowIndex) * tileSize.height
)
reuseTile.name = thisTile
tiles.append(reuseTile)
main.addChild(reuseTile)
}
}

}
```

```swift
let texture = tileAtlas.textureNamed("tile_\(thisTile)")
```

```swift
import SpriteKit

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
import SpriteKit

class GameScene: SKScene {
    var gameManager:GameManager!

    override func didMoveToView(view: SKView) {
        anchorPoint = CGPoint(x: 0.5, y: 0.5)
        gameManager = GameManager(main: self)
    }

    override func touchesBegan(touches: Set<UITouch>, withEvent event: UIEvent?) {
    }

    override func update(currentTime: CFTimeInterval) {
    }
}
```

class GameScene: SKScene, SKPhysicsContactDelegate {
    physicsWorld.contactDelegate = self

    func didBeginContact(contact: SKPhysicsContact) {
    }

    class func didCollideWith(contact:SKPhysicsContact, collideA:UInt32, collideB:UInt32) -> Bool {
        let bitMaskA = contact.bodyA.categoryBitMask
        let bitMaskB = contact.bodyB.categoryBitMask
        let b = bitMaskA & collideA != 0
        let c = bitMaskB & collideB != 0
        let a = bitMaskB & collideA != 0
        let d = bitMaskA & collideB != 0
        return (b && c) || (a && d)
    }
}

func didBeginContact(contact: SKPhysicsContact) {
    if GameHelpers.didCollideWith(contact: contact,
        collideA: GameHelpers.Character.Ghost.rawValue,
        collideB: GameHelpers.Character.Hero.rawValue) {
        print("ghost and hero collided")
    }
}
```

```swift
class func getNodeWith(contact contact:SKPhysicsContact, nodeName:String) -> SKNode? {
    if contact.bodyA.node != nil &&
        contact.bodyA.node!.name != nil &&
        contact.bodyA.node!.name == nodeName {
        return contact.bodyA.node!
    } else if contact.bodyB.node != nil &&
        contact.bodyB.node!.name != nil &&
        contact.bodyB.node!.name == nodeName {
        return contact.bodyB.node!
    } else {
        return nil
    }
}
```

override init(texture: SKTexture?, color: UIColor, size: CGSize) {
    super.init(texture: texture, color: color, size: size)
    physicsBody = SKPhysicsBody(circleOfRadius: size.width/2.0)
    physicsBody?.affectedByGravity = false
    physicsBody?.categoryBitMask = GameHelpers.Character.Hero.rawValue
    physicsBody?.collisionBitMask =
        GameHelpers.Character.Wall.rawValue |
        GameHelpers.Character.Diamond.rawValue |
        GameHelpers.Character.Ghost.rawValue
    physicsBody?.contactTestBitMask =
        GameHelpers.Character.Diamond.rawValue |
        GameHelpers.Character.Ghost.rawValue
}

override init(texture: SKTexture?, color: UIColor, size: CGSize) {
    super.init(texture: texture, color: color, size: size)
    physicsBody = SKPhysicsBody(circleOfRadius: size.width/2.0)
    physicsBody?.affectedByGravity = false
    physicsBody?.categoryBitMask = GameHelpers.Character.Ghost.rawValue
    physicsBody?.collisionBitMask =
        GameHelpers.Character.Wall.rawValue
}

override init(texture: SKTexture?, color: UIColor, size: CGSize) {
    super.init(texture: texture, color: color, size: size)
    physicsBody = SKPhysicsBody(circleOfRadius: size.width/2.0)
    physicsBody?.affectedByGravity = false
    physicsBody?.categoryBitMask = GameHelpers.Character.Diamond.rawValue
    physicsBody?.contactTestBitMask = GameHelpers.Character.Hero.rawValue
}

override init(texture: SKTexture?, color: UIColor, size: CGSize) {
    super.init(texture: texture, color: color, size: size)
    physicsBody = SKPhysicsBody(circleOfRadius: size.width/2.0)
    physicsBody?.dynamic = false
    physicsBody?.categoryBitMask = GameHelpers.Character.Wall.rawValue
}
```

```swift
public func moveTo(location location:CGPoint) {
    removeAllActions()
    let path = CGPathCreateMutable()
    CGPathMoveToPoint(path, nil, position.x, position.y)
    CGPathAddLineToPoint(path, nil, location.x, location.y)
    runAction(SKAction.followPath(path, asOffset: false, orientToPath:
    false, speed: 500))
}
```

```swift
public func cancelMove() {
    removeAllActions()
}
```
