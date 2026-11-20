Of course, this `switch` statement must be exhaustive (see Chapter 1, “Getting Your Feet Wet: Variables, Constants, and Loops”). This example prints out was clubs.

# ## Associated Values

You will often want to associate a value with a member of an enum. Having the member itself is helpful, but sometimes you need more information. Here’s how you could create a `Computer` enum to get an idea of what I mean:

Click here to view code image

```
```
enum Computer {
    //ram and processor
    case Desktop(Int, String)
    //screen size, model
    case Laptop(Int, String)
    //screen size, model, weight
    case Phone(Int, String, Double)
    //screen size, model, weight
    case Tablet(Int, String, Double)
}
var tech:Computer = .Desktop(8, "i5")
```
```

Here you have made a computer that is of type `Computer`, with a value of `Desktop`, and with 8GB of RAM and an i5 processor. Notice how you can give each member value different required associated values. `Desktop` has `Int` and `String`, and `Phone` has `Int`, `String`, and `Double`. To use this `Computer` enum in a theoretical app, you would make the user choose a technology. You could have her choose a desktop, laptop, phone, or tablet. After she chooses, you could specify the RAM and processor. If she chose a desktop, she would provide the screen size and model. If she chose a laptop, phone, or tablet, she would provide the size, model, and weight.

Now you can check the selected `tech` value by using a `switch` statement and simultaneously grabbing the associated values:

Click here to view code image

```
```
switch tech {
    case .Desktop(let ram, let processor):
        print("We chose a desktop with \(ram) and a \(processor) processor")
    case .Laptop(let screensize):
        print("We chose a laptop which has a \(screensize) in screen")
    default:
        print("We chose some other unimportant computer.")
}
```
```

You see here that you can grab the associated values out of the chosen `Computer` member by assigning a constant using `let`. Notice that you have to write `let` twice if the enum member has multiple associated values. Of course, there is a shorthand way to write this without writing `let` twice. Here’s a more concise way:

Click here to view code image

```
```
switch tech {
    case let .Desktop(ram, processor):
        print("We chose a desktop with \(ram) and a \(processor) processor")
    case let .Laptop(screensize):
        print("We chose a laptop which has a \(screensize) in screen")
```
```