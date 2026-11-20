

```swift
class Car {
    var name = "Ford"
    var distance = 0
    func gas() {
        _spinWheels()
    }

    func _spinWheels() {
        //some complicated car stuff goes here.
        distance += 10
    }
}

var car1 = Car()
print(car1.distance) // 0
car1.gas()
car1.distance // 10
```

```swift
class Car {
    var name = "Ford"
    var distance = 0

    class func getCarVersion() -> String {
        return "5.0.1"
    }
}

var car1 = Car()
print(car1.distance)
Car.getCarVersion()
```

```swift
class Car {
    var name = "Ford"
    var distance = 0
    func go(distance:Int) {
        self.distance += distance
    }
}
```

```swift
class Animal {
    var name:String
    var numberOfLegs:Int
    func move() -> String{
        return "\(name) is moving."
    }
    init(name:String,numberOfLegs:Int) {
        self.name = name
        self.numberOfLegs = numberOfLegs
    }
}

class Dog:Animal {
    var breed:String
    override func move() -> String {
        return "\(name) the \(breed) is moving."
    }
    init(name: String, numberofLegs: Int,breed:String) {
        self.breed = breed
        super.init(name: name, numberofLegs: numberofLegs)
    }
}

class Bichon:Dog {
    var fluffynessLevel:Double
    init(name:String, numberofLegs: Int, breed: String, fluffynessLevel:Double) {
        self.fluffynessLevel = fluffynessLevel
        super.init(name: name, numberofLegs: numberofLegs, breed: breed)
    }
}

var penny = Bichon(name: "Penny", numberOfLegs: 4, breed: "Bichon",
    fluffynessLevel: 100.1)
penny.move() // "Penny the Bichon Frise is moving."
```

https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SpriteKitFramework_Ref/index.html#//apple_ref/doc/uid/TP40013041

https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SpriteKitFramework_Ref/index.html#classes

https://developer.apple.com/library/ios/documentation/SpriteKit/Reference/SKScene_Ref/index.html#//apple_ref/occ/cl/SKScene

```swift
public class SKScene : SKEffectNode {
```

```swift
public class SKEffectNode : SKNode {
```

skView.ignoresSiblingOrder = true

scene.size = CGSize(width: 1024, height: 766)

scene.size = CGSize(width: 1024, height: 766)

scene.size = CGSize(width: CGFloat(1024), height: CGFloat(766))

```swift
class GameScene: SKScene {
    override func didMoveToView(view: SKView) {
    }

    override func touchesBegan(touches: Set<UITouch>, withEvent event: UIEvent?) {
        /* Called when a touch begins */

        for touch in touches {
            let location = touch.locationInNode(self)
        }
    }

    override func update(currentTime: CFTimeInterval) {
        /* Called before each frame is rendered */
    }
}
```

scene.size = CGSize(width: 1024, height: 766) // remove this line

```swift
override func didMoveToView(view: SKView) {
    let xy = 0.5;
    anchorPoint = CGPoint(x: xy, y: xy)
    let background = SKSpriteNode(imageNamed: "bg")
    addChild(background)
}
```

```swift
override func didMoveToView(view: SKView) {
    let xy = 0.5;
    anchorPoint = CGPoint(x: xy, y: xy)
    let background = SKSpriteNode(imageNamed: "bg")
    background.position.x += 10
    background.position.y += 10
    addChild(background)
}
```

```javascript
function nameClosure() {
    var name = "Skip Tastic"
    function sayYourName() {
        console.log(name);
    }

    return sayYourName;
}

var yourName = nameClosure()
yourName()
```

```swift
func nameClosure() -> () -> () {
    var name = "Skip Tastic"
    func sayYourName() {
        print(name)
    }
    return sayYourName
}
var yourName = nameClosure()
yourName()
```

```swift
var names = ["john","sam","zed","bob","harry","noa"]
func alphabetical(s1:String,s2:String) -> Bool {
    return s1 < s2
}
names.sort(alphabetical)
```

```swift
var alphabetical = {(s1:String, s2:String) -> Bool in s1 < s2}
```

```swift
sort(&names,{(s1:String, s2:String) -> Bool in s1 < s2})
```

```swift
names = names.sort({s1, s2 in s1 < s2})
```

```swift
names = names.sort({$0 < $1})
```

```swift
class Car:Comparable,Equatable {
    var name:String

    init(name:String) {
        self.name = name
    }
}
```

```swift
func ==(lhs: Car, rhs: Car) -> Bool{
    return lhs.name == rhs.name
}
func <=(lhs: Car, rhs: Car) -> Bool{
    return lhs.name <= rhs.name
}
func >=(lhs: Car, rhs: Car) -> Bool{
    return lhs.name >= rhs.name
}
func >(lhs: Car, rhs: Car) -> Bool{
    return lhs.name > rhs.name
}
func <(lhs: Car, rhs: Car) -> Bool {
    return lhs.name < rhs.name
}
```

```swift
var cars = [Car(name:"Ford"), Car(name:"Mercedes")]
cars.sort({$0 < $1})
print(cars)
```

```swift
func increment(n:Int) -> () ->Int {
    var i = 0
    let incrementByN = {
        () -> Int in
        i += n
        return i
    }
    return incrementByN
}
var inner = increment(4)
inner() //4
inner() //8
inner() //12
```

```swift
var c1:Car? = Car(name: "Ford")
```

```swift
class Car {
    var driver:Driver?
    init() {
        print("INITTING Car")
    }
    deinit {
        print("DEINITTING Car")
    }
}
class Driver {
    var car:Car?
    init() {
        print("INITTING Driver")
    }
    deinit {
        print("DEINITTING Driver")
    }
}
```

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    var car:Car? = Car()
    var driver:Driver? = Driver()
    car!.driver = driver
    driver!.car = car
    car = nil
    driver = nil
}
```

```swift
class Driver {
    unowned var car:Car
    init(car:Car) {
        self.car = car
        print("INITTING Driver")
    }
    deinit {
        print("DEINITTING Driver")
    }
}
```

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    var car:Car? = Car()
    var driver = Driver(car: car!)
    car!.driver = driver
    driver.car = car!
    car = nil
}
```

```swift
class Car {
    var make:String
    var model:String
    var year:Int

    init(make:String,model:String,year:Int) {
        self.make = make
        self.model = model
        self.year = year
        print("INITTING Car")
    }

    lazy var fullName:() -> String = {
        return "\(self.year) \(self.make) \(self.model)"
    }

    deinit {
        print("DEINITTING Car")
    }
}
```

```swift
override func viewDidLoad() {
    super.viewDidLoad()
    var car:Car? = Car(make: "Ford", model: "Taurus", year: 1997)
    print(car!.fullName())
    car = nil
}
```

```swift
class Car {
    var make:String
    var model:String
    var year:Int

    init(make:String,model:String,year:Int) {
        self.make = make
        self.model = model
        self.year = year
        print("INITTING Car")
    }

    lazy var fullName:() -> String = {
        [unowned self] in
        return "\(self.year) \(self.make) \(self.model)"
    }

    deinit {
        print("DEINITTING Car")
    }
}
```

