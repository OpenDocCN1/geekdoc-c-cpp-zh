# Protocol Composition

Protocol composition is a fancy term for making a type adopt multiple protocols at once.
If you need to make a type adopt multiple protocols, you use this syntax:

```
protocol<Protocol1, Protocol2>
```

Inside the angled brackets, you place the multiple protocols that you want the type to
inherit. When you do this, you are creating a temporary local protocol that has the
combined requirements of all the protocols you’ve listed.

Let's make a sort of powered speaker that uses protocol composition:

Click here to view image

```
import UIKit

protocol Powered {
    var on:Bool { get set }
    func turnOn()
    func turnOff()
}

protocol Audible {
    var volume:Float { get set }
    func volumeUp()
    func volumeDown()
}

class Speaker:NSObject, Powered,Audible {
    var on:Bool = false
    var volume:Float = 0.0
    var maxVolume:Float = 10.0

    func desc() -> String {
        return "Speaker: volume \(self.volume)"
    }

    func turnOn() {
        if on {
            print("already on")
        }
        on = true
        print("Powered on")
    }
    func turnOff() {
        if !on {
            print("already off")
        }
        on = false
        volume = 0.0
        print("Powered off")
    }
    func volumeUp() {
        if volume < maxVolume {
            volume += 0.5
        }
        print("Volume turned up to \(volume)")
    }
    func volumeDown() {
        if volume > 0 {
            volume -= 0.5
        }
        print("Volume turned down to \(volume)")
    }
}
```