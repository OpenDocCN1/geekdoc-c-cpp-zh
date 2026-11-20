```
```
switch tech {
case let .Desktop(ram, processor):
    print("We chose a desktop with \(ram) and a \(processor) processor")
case let .Laptop(screensize):
    print("We chose a laptop which has a \(screensize) in screen")
default:
    print ("We chose some other unimportant computer.")
}
```
```