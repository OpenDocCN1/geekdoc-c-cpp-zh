```
class Dog:Walkable {
    var name = "Penny"
    func walk(numOfSteps numOfSteps:Int) {
        print("The dog is walking \(numOfSteps) steps")
    }
}

let dog = Dog()
let human = Human()
var walkers = [Walkable]()
walkers.append(dog)
walkers.append(human)
for walker in walkers {
    walker.walk(numOfSteps:10)
}
```