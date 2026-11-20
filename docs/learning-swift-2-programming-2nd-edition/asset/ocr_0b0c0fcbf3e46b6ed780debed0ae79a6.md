```
class Bear:Equatable,Comparable, CustomStringConvertible{
    var name = "Black Bear"
    var weight = 0
    var description:String {
        return self.name
    }
    func growl() {
        print("Growllll!!!!")
    }
}

func == (lhs:Bear, rhs:Bear) -> Bool {
    return lhs.name == rhs.name
}

func < (lhs:Bear, rhs:Bear) -> Bool {
    return lhs.weight < rhs.weight
}

var bear1 = Bear()
bear1.name = "Black Bear"
bear1.weight = 275
print("Our bear is \(bear1)")
var bear2 = Bear()
bear2.name = "Black Bear"
bear2.weight = 220
print("Our bear is \(bear2)")

print(bear1 == bear2)
print(bear1 < bear2)
```