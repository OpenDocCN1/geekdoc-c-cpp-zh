

```objective-c
[UIView animateWithDuration:1.50 delay:0
options:(UIViewAnimationOptionCurveEaseOut |
UIViewAnimationOptionBeginFromCurrentState)
animations:^{
    //do animations here.
}];
```

```swift
UIView.animateWithDuration(1.50) {
    // do animations here.
}
```

```swift
UIView.animateWithDuration(1.50, animations: {
    // do animations here.
})
```

```swift
func gimmeAClosure(yumClosures: ()->()) {
    //some good stuff goes here
}
```

```swift
class Hand {
    let fingers = ["thumb","index","middle","ring","pinky"]
    subscript(i:Int) -> String{
        return fingers[i]
    }
}
let hand = Hand()
print("I had to use my \(hand[2]) finger on the way into work today.")
```

```swift
class Hand {
    var fingers = ["thumb","index","middle","ring","pinky"]
    subscript(i:Int) -> String{
        get{
            return fingers[i]
        }
        set{
            fingers[i] = newValue
        }
    }
}
let hand = Hand()
//Not everyone calls it a pinky. Let's rename it to pinkie.
hand[4] = "pinkie"
print("I use my \(hand[4]) when I drink tea.")
```

```swift
subscript (subRange: Range<Int>) -> Slice<T>
```

```swift
class Candianizer{
    subscript(sentence:String) -> String {
        return sentence + " ay!"
    }
}
var candianizer = Candianizer()
candianizer["Today is a good day"] //Today is a good day ay!
```

```swift
var beethovenByOpus = [67:"Symphony No. 5",
53:"Waldstein",
21:"Symphony No. 1 in C major"]
beethovenByOpus [67]
```

```swift
class Level {
    //[Array<Int>]
    var map = [[0,0,0,1,1],
               [1,1,1,0,0],
               [1,1,1,0,1]]
    subscript(row:Int,col:Int) -> Int {
        return map[row][col]
    }
}
var level1 = Level()
level1[0,4]
```

```swift
struct Level {
//[Array<Int>]
var map = [[0,0,0,1,1],
           [1,1,1,0,0],
           [1,1,1,0,1,1]]
func rowIsValid(row:Int) -> Bool {
    return row < map.count
}
func colIsValid(row:Int,col:Int) -> Bool {
    return col < map[row].count
}
subscript(row:Int,col:Int) -> Int {
    get{
        assert(rowIsValid(row), "Row does not exist")
        assert(colIsValid(row,col: col), "Column does not exist")
        return map[row][col]
    }
}
}
var level1 = Level()
```

```swift
var b:UInt8 = 0b00001111 // 15
~b // 240
```

```swift
var a:UInt8 = 0b10101010 //170
var b:UInt8 = 0b01010101 //85
a&b //0
```

```swift
var a:UInt8 = 0b11111010 //250
var b:UInt8 = 0b01010111 //87
a&b //82
```

```swift
var a:UInt8 = 0b11111010 //250
var b:UInt8 = 0b01010111 //87
a|b //255
```

```swift
var a:UInt8 = 0b11010010 //210
var b:UInt8 = 0b01010110 //86
a|b //214
```

```swift
var a:UInt8 = 0b11010101 //213
a << 1 //170
```

```swift
Int32.max // 2,147,483,647
Int32.min // -2,147,483,647
Int16.max // 32,767
// etc....
var a:Int32 = 2_147_483_649 // ERROR: integer literal overflows
// when stored into 'Int32'
```

```swift
enum DrinkType:UInt8 {
    case Cognac = 1, Bitters, Gin, Dry_Vermouth, Absolut
}
struct Ingredient:Equatable {
    var quantity = 0.0
    var type:DrinkType = .Cognac
}
func == (a:Ingredient,b:Ingredient) -> Bool {
    if a.quantity == b.quantity {
        if a.type == b.type {
            return true
        }
    }
    return false
}

var someGin = Ingredient(quantity: 2.5, type: .Gin)
var someDryVermouth = Ingredient(quantity: 0.5,type: .Dry_Vermouth)
var someAbsolut = Ingredient(quantity: 2.5, type: .Absolut)
```

```swift
var dryMartini = [someGin,someDryVermouth]
var absolutGibson = [someAbsolut,someDryVermouth]
var availableDrinks = ["Dry Martini":dryMartini,"Absolute Gibson":absolutGibson]

class Drink {
    var contents = [Ingredient]()

    func serveIt() -> String {
        for (key,value) in availableDrinks {
            if contents == value {
                return "Serving \(key)"
            }
        }
        return "Drink not available."
    }
}

var drink = Drink()
drink.contents.append(someGin)
drink.contents.append(someDryVermouth)
drink.serveIt()
```

```swift
postfix func ++ (inout a:Ingredient) -> Ingredient {
    a.quantity += 1
    return a
}
var someGin = Ingredient(quantity: 2.5, type: .Gin)
someGin++
```

```swift
func ~*^**~ (a:Ingredient,b:Ingredient) -> Ingredient {
    let c = sqrt(a.quantity)
    let d = sqrt(b.quantity)
    let e = pow(c, d)
    return Ingredient(quantity: e, type: a.type)
}

var someDryVermouth = Ingredient(quantity: 0.5,type: .Dry_Vermouth)
var someAbsolut = Ingredient(quantity: 2.5, type: .Absolut)
var newIng = someDryVermouth ~*^**~ someAbsolut
newIng.quantity //0.578115871271409
```

```swift
prefix operator --- {}
prefix func --- (inout a:Ingredient) -> Ingredient {
    a.quantity -= 2
    return a
}
---someGin
```

```swift
postfix operator +++ {}
postfix func +++ (inout a:Ingredient) -> Ingredient {
    a.quantity += 2
    return a
}
someGin++
```

```swift
import UIKit
class Service {
    var url = "http://i.imgur.com/j74SykU.gif"
    func getGIF(callback: (NSData)->() ) {
        request(url,callback: callback)
    }
    func request(url:String,callback: (NSData)->() ) {
        let nsURL = NSURL(string: url)
        let task = NSURLSession.sharedSession().dataTaskWithURL(nsURL!) {
            (data,response,error) in
            callback(data!)
        }
        task.resume()
    }
}
```

```swift
func loadGIF() {
    service.getGIF() {
        (data) in
        println("Got GIF: \(data.length)")
    }
}
```

```swift
func loadGIF() {
    service.getGIF() {
        (data) in
            var bytes = [UInt8](count:data.length, repeatedValue:0)
            data.getBytes(&bytes, length: data.length)
            print(bytes.count)
    }
}
```

```swift
func loadGIF() {
    service.getGIF() {
        (data) in
            print(NSString(data:
            data.subdataWithRange(NSMakeRange(0, 6)), encoding:
            NSUTF8StringEncoding))
        }
    }
}
```

```swift
func loadGIF() {
    service.getGIF() {
        (data) in
        var current = 0
        var newCurrent = 0
        print(NSString(data: data.subdataWithRange(NSMakeRange(0,
        6)), encoding: NSUTF8StringEncoding))
        current = 6
        var width = [UInt16](count:1, repeatedValue:0)
        newCurrent = current + 2
        data.getBytes(&width, range: NSMakeRange(current, newCurrent))
        current = newCurrent
        print(width)
        var height = [UInt16](count:1, repeatedValue:0)
        newCurrent = current + 2
        data.getBytes(&height, range: NSMakeRange(current, newCurrent))
        current = newCurrent
        print(height)
    }
}
```

```swift
var packed = [UInt8](count:1, repeatedValue:0)
data.getBytes(&packed, range: NSMakeRange(current, 1))
var hasGlobalColorTable = false
if packed[0] & 1 == 1 {
    //odd first bit is 1
    hasGlobalColorTable = true
}
var restOfLogicalScreenDescriptor = 3
current = current + restOfLogicalScreenDescriptor
print(hasGlobalColorTable)
```

```swift
protocol MyProtocol {
    var someProp:String { get set }
}
```

```swift
class MyClass:MyProtocol {
}
```

