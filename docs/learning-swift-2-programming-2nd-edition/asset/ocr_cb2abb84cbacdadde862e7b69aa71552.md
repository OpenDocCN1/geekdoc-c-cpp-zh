```
```
protocol Walkable {
    func walk(numOfSteps numOfSteps:Int)
}
```
```

```
```
protocol Runnable {
    func run(howFarInMiles howFarInMiles:Float)
}
```
```

```
```
protocol Doggable: Walkable, Runnable {
    func bark()
}
```
```

```
```
class Dog: Doggable {
    func walk(numOfSteps numOfSteps:Int) {
        print("Dog will walk \(numOfSteps) steps")
    }
}
```
```