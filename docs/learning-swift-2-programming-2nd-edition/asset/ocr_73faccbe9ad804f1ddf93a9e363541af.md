```
class Human:Walkable {
    var name = "John"
    func walk(numOfSteps numOfSteps:Int) {
        print("Human is walking \(numOfSteps) steps")
    }
}
func runWalker(walker:Walkable) {
    walker.walk(numOfSteps:10)
}
var somethingThatWalks = Human()
runWalker(somethingThatWalks)
```