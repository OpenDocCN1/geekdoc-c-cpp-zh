

var myFunc: (Int) -> Int = double

var myString:String = "Hey there buddy!"

```swift
func triple(num:Int) -> Int {
    return num * 3
}
```

```swift
func modifyInt(number number: Int, modifier:(Int) -> Int) -> Int {
    return modifier(number)
}
```

let doubledValue = modifyInt(number: 15, modifier: double)
// doubledValue == 30
let tripledValue = modifyInt(number: 15, modifier: triple)
// tripledValue == 45

```swift
var map = [ [0,0,0,0,2,0,0,0,0,0],
            [0,1,0,0,0,0,0,0,0,1,0],
            [0,1,0,0,0,0,0,0,0,1,0],
            [0,1,0,1,1,1,1,0,1,0],
            [3,0,0,0,0,0,0,0,0,0]]

var currentPoint = (0,4)
func setCurrentPoint() {
    for (i,row) in map.enumerate(){
        for (j,tile) in row.enumerate(){
            if tile == 3 {
                currentPoint = (i,j)
                return
            }
        }
    }
}

setCurrentPoint()

func moveForward() -> Bool {
    if currentPoint.1 - 1 < 0 {
        print("Off Stage")
        return false
    }

    if isWall((currentPoint.0,currentPoint.1 - 1)) {
        print("Hit Wall")
        return false
    }

    currentPoint.1 -= 1
    if isWin((currentPoint.0,currentPoint.1)) {
        print("You Won!")
    }

    return true
}

func moveBack() -> Bool {
    if currentPoint.1 + 1 > map.count - 1 {
        print("Off Stage")
        return false
    }

    if isWall((currentPoint.0,currentPoint.1 + 1)) {
        print("Hit Wall")
        return false
    }

    currentPoint.1 += 1
    if isWin((currentPoint.0,currentPoint.1)) {
        print("You Won!")
    }

    return true
}
```

```swift
func moveLeft() -> Bool {
    if currentPoint.0 - 1 < 0 {
        return false
    }
    if isWall((currentPoint.0 - 1,currentPoint.1)) {
        print("Hit Wall")
        return false
    }
    currentPoint.0 -= 1
    if isWin((currentPoint.0,currentPoint.1)) {
        print("You Won!")
    }
    return true
}
```

```swift
func moveRight() -> Bool {
    if currentPoint.0 + 1 > map.count - 1 {
        print("Off Stage")
        return false
    }
    if isWall((currentPoint.0 + 1,currentPoint.1)) {
        print("Hit Wall")
        return false
    }
    currentPoint.0 += 1
    if isWin((currentPoint.0,currentPoint.1)) {
        print("You Won!")
    }
    return true
}
```

```swift
func isWall(spot: (Int, Int)) -> Bool {
    if map[spot.0][spot.1] == 1 {
        return true
    }
    return false
}

func isWin(spot: (Int, Int)) -> Bool {
    print(spot)
    print(map[spot.0][spot.1])
    if map[spot.0][spot.1] == 2 {
        return true
    }
    return false
}

moveLeft()
moveLeft()
moveLeft()
moveLeft()
moveBack()
moveBack()
moveBack()
moveBack()
```

enum Suit {
    //... enum implementation goes here
}

var thisCardSuit = Suit.Clubs

var thisCardSuit:Suit // declaring the type suit.
thisCardSuit = .Clubs // Because suit is declared, we don't need to write
Suit.Clubs // Just .Clubs

```swift
func showImagePickerForSourceType(imageView:UIImageView,
sourceType:UIImagePickerControllerSourceType) {...}
```

showImagePickerForSourceType(imageView, .Camera)

```swift
enum Computer {
    //ram and processor
    case Desktop(Int,String)
    //screen size, model
    case Laptop(Int, String)
    //screen size, model, weight
    case Phone(Int, String, Double)
    //screen size, model, weight
    case Tablet(Int, String, Double)
}
var tech:Computer = .Desktop(8, "i5")
```

```swift
switch tech {
case .Desktop(let ram, let processor):
    print("We chose a desktop with \(ram) and a \(processor) processor")
case .Laptop(let screensize):
    print ("We chose a laptop which has a \(screensize) in screen")
default:
    print ("We chose some other unimportant computer.")
}
```

```swift
switch tech {
case let .Desktop(ram, processor):
    print("We chose a desktop with \(ram) and a \(processor) processor")
case let .Laptop(screensize):
    print("We chose a laptop which has a \(screensize) in screen")
default:
    print ("We chose some other unimportant computer.")
}
```

```swift
enum Suit:Int {
    case Clubs = 1, Hearts, Diamonds, Spades
}
var chosenSuit = Suit.Diamonds
```

Suit(rawValue: 3) == chosenSuit // true

```swift
enum Suit:Int {
    case Clubs = 1, Hearts, Diamonds, Spades
}
var result = "Don't know yet."
if let theSuit = Suit(rawValue: 3) {
    switch theSuit {
    case .Clubs:
        result = "You chose clubs"
    case .Hearts:
        result = "You chose hearts"
    case .Diamonds:
        result = "You chose diamonds"
    case .Spades:
        result = "You chose spades"
    }
} else {
    result = "Nothing"
}
result // You chose diamonds
```

var somePlaceOnEarth = GeoPoint()

somePlaceOnEarth.lat = 21.11111

somePlaceOnEarth.long = 24.232323

var somePlaceOnEarth = GeoPoint(lat: 21.1111, long: 24.23232)

```swift
struct Point {
    var x:Int, y:Int
}

struct Size {
    var width:Int, height:Int
}

struct Rect {
    var origin:Point, size:Size

    func center() -> Point {
        let x = origin.x + size.width/2
        let y = origin.y + size.height/2

        return Point(x: x, y: y)
    }
}
```

var one = 1,two = 2, three = 3

var rect:Rect = Rect() // error: missing parameter for 'origin' in call

var point = Point(x: 0, y: 0)
var size = Size(width: 100, height: 100)
var rect:Rect = Rect(origin: point, size: size)
rect.size.height
rect.center()

```swift
struct someStruct {
    var property1 = "Hi there"
    func method1() {
        property1 = "Hello there"
        // property1 belongs to the class itself
        // so we can't change this with making some changes
    }
    // ERROR: cannot assign to 'property1' in 'self'
}
```

```swift
struct someStruct {
    var property1 = "Hi there"
    mutating func method1() {
        property1 = "Hello there"
    }
    // does not throw an error! YAY
}
```

cannot assign 'property1' in 'self'

```swift
struct someStruct {
    func method1() {
        var property2 = "Can be changed"
        property2 = "Go ahead and change me"
    }
}
```

class FirstClass {
    // class implementation goes here
}

```swift
class Car {
    let make:String
    let model:String
    let year:Int
}
// error: class 'Car' has no initializers
```

```swift
struct GeoPoint {
    var x = 0.0
    var y = 0.0
    var length = 0.0
    init() {
        
    }
    init(x:Double,y:Double) {
        self.x = x
        self.y = y
    }
    init(length:Double) {
        self.length = length
    }
}
var regularPoint = GeoPoint()
var pointWithSize = GeoPoint(x: 2.0, y: 2.0)
var otherPoint = GeoPoint(length: 5.4)
```

```swift
class Car {
    var name:String = "Honda" {
        willSet(newName) {
            print("About to set the new name to \(newName)")
        }
        didSet(oldName) {
            print("We just set 'name' to the new name \(name) from the old name \(oldName)")
        }
    }
}
var car1:Car = Car()
car1.name = "Ford"
// About to set the new name to Ford
// just set name to the new name Ford from the old name Honda
```

