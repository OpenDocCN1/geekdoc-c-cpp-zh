

## 协议组合

协议组合是一个听起来很高级的术语，指让一个类型同时采纳多个协议。
如果需要让一个类型采纳多个协议，你使用这种语法：

```
protocol<Protocol1, Protocol2>
```

在尖括号内，你放置希望类型继承的多个协议。这样做时，你创建了一个临时的本地协议，它具有你列出的所有协议的综合要求。

让我们来做一个使用协议组合的有源扬声器示例：

点击此处查看图片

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

class Speaker: NSObject, Powered, Audible {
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

```
var speakers:[protocol<Powered, Audible>] = []
for n in 1...10 {
    speakers.append(Speaker())
}
func turnUpAllSpeakers() {
    for speaker in speakers {
        turnUpSpeaker(speaker)
    }
}
func turnDownAllSpeakers() {
    for speaker in speakers {
        turnDownSpeaker(speaker)
    }
}
func turnUpSpeaker(speaker:protocol<Powered, Audible>) {
    if !speaker.on {
        speaker.turnOn()
    }
    speaker.volumeUp()
    print(speaker)
}
func turnDownSpeaker(speaker:protocol<Powered, Audible>) {
    if !speaker.on {
        speaker.turnOn()
    }
    speaker.volumeDown()
    print(speaker)
}
turnUpAllSpeakers()
```

在我解释其他任何内容之前，我想指出一些非常有趣的信息。有一个名为 `Printable` 的协议，它允许你输出类型的文本表示。要采纳 `Printable`，你必须在类中添加一个 description getter。这并不会让你的类的文本输出发送到 `print()`。还有一个名为 `DebugPrintable` 的协议，它与 `Printable` 做同样的事情，但专门用于调试目的。这个协议也 *不会* 打印到 `print()` 输出。（据我所知）覆盖类的 `print()` 表示输出的唯一方法是继承自 `NSObject` 并创建一个返回 `String` 的 description 方法。你将 description 输出到该函数，而 `print()` 打印你的自定义输出。不过，请记住，Swift 中没有基类，不像 JavaScript、Java 和许多其他编程语言那样。你并不是从某个宏大的基类继承 description；它只是碰巧与该类相关联。另外，要使用 `NSObject`，请确保导入 UIKit 或类似的框架。

类 `Speaker` 采纳了两个协议：`Powered` 和 `Audible`。协议组合在两个地方发生。你声明一个只接受采纳这两个协议的类型的数组。你还创建一个 `turnUpSpeaker` 方法，它接受由这两个协议组成的临时协议。幸运的是，`Speaker` 类正好符合要求，你可以传入一个 `Speaker`。你为 `Speaker` 提供了开关机的方式以及调高和调低音量的方式。你提供了最大音量，以免超过该音量，并且在打开扬声器前检查确保它已开启。你在循环中使用 `range` 运算符创建十个扬声器。

为什么要使用协议组合？有时你有必须匹配多个协议的类型，你可以创建一个临时协议来满足要求。

## 协议遵从性

有时有必要检查一个类型是否属于某种协议类型。例如，如果你创建一个遵从 Humanizable 的 Human 类，你想检查一个对象数组，看其中的元素是否遵从该协议。你使用 is 和 as 关键字将类型向下转型，以检查其对协议的遵从性。

使用 is 关键字，如果实例遵从协议则返回 true，如果你不需要将向下转型的实例传递到 if 语句的内部作用域，这是一个很好的方法。如果你确实需要对向下转型实例的引用，可以使用可选的 as? 关键字。以下是同时使用这两个关键字的示例。请注意，为了使此操作成为可能，你需要添加一些额外的细节：

点击此处查看代码图片

```
import Foundation
@objc protocol Animatable {
    var name:String { get set }
}

@objc protocol Humanizable:Animatable {
    var language:String { get set }
}

@objc protocol Bearable:Animatable {
    func growl()
}

class Human:Humanizable {
    @objc var name:String = "Frank"
    @objc var language:String = "English"
}

class Bear:Bearable {
    @objc var name = "Black Bear"
    @objc func growl() {
        print("Growllll!!!")
    }
}

class Other:Animatable {
    @objc var name = "Other"
}

var lifeCollection:[AnyObject] = [Human(),Bear(),Other()]

for life in lifeCollection {
    print(life)
    if life is Humanizable {
        print("is human")
    }
    if let humanizable = life as? Humanizable {
        print(humanizable.language)
    }
}
```

为了使此操作正常工作，你必须添加 @objc 特性。当你希望 Swift 代码可供 Objective-C 代码使用时，会使用这个特性。但在这里，你并不是为此目的使用它。如果你想检查协议遵从性，即使你不与 Objective-C 代码交互，也必须用该特性标记协议。

你可以看到，当你使用 `as?` 可选项时，你可以调用 `Human` 的 `language` 属性，否则它只是 `AnyObject`。如果你尝试从 `is` 向下转型中获取 `Human` 的 `language` 属性，你会得到一个错误：`error: 'AnyObject' does not have a member named 'language'.` 这是因为你从未真正将 `AnyObject` 向下转型为 `Humanizable`。这非常强大，因为你有继承其他协议的协议。如果你检查 `Animatable` 的遵从性，你会得到更广泛的范围。

**注意**

@objc 特性只能由类采纳，不能由结构体或枚举采纳。

当你遍历数组时，你使用 `is` 和 `as?` 检查协议的遵从性。在 `as?` 的情况下，如果匹配且元素确实遵从协议，可选项会被解包并使用可选绑定分配给 `let`。此时，数组的元素不再是 `AnyObject`，而是被识别为 `Humanizable` 类型。对象本身没有改变，只是在存储到常量时被临时向下转型。

## 可选协议前提条件

如果你通过 Command+点击协议来查看 Swift 的伪代码，你会发现其中许多都有可选要求。例如，当你启动任何类型的新项目时，你可以检查 `UIApplicationDelegate`，你应该会看到类似图 8.1 所示的内容。

```
protocol UIApplicationDelegate : NSObjectProtocol {

optional func applicationDidFinishLaunching(application: UIApplication)
@availability(iOS, introduced=6.0)
optional func application(application: UIApplication,
AnyObject?) -> Bool
@availability(iOS, introduced=3.0)
optional func application(application: UIApplication,
AnyObject?) -> Bool

optional func applicationDidBecomeActive(application: UIApplication)
optional func applicationWillResignActive(application: UIApplication)
optional func application(application: UIApplication,
openURL: URL, sourceApplication: String?, annotation: AnyObject?) -> Bool
@availability(iOS, introduced=4.2)
optional func application(application: UIApplication,
AnyObject?) -> Bool // no equiv. notification. ret

optional func applicationDidReceiveMemoryWarning(application: UIApplication)
optional func applicationWillTerminate(application: UIApplication)
optional func applicationSignificantTimeChange(application: UIApplication)

optional func application(application: UIApplication,
UIInterfaceOrientation, duration: NSTimeInterval)
optional func application(application: UIApplication,
UIInterfaceOrientation)

optional func application(application: UIApplication,
optional func application(application: UIApplication,
```

### 图 8.1 UIApplicationDelegate 协议

你可以看到，该协议的大多数方法都是可选的，因此不需要实现。你可以将任何方法标记为可选，这样如果方法未实现，编译器就不会抛出错误。尽管你在图 8.1 中看不到，但如果你计划创建可选方法，需要用 @objc 特性标记协议。即使你不打算让你的代码可供 Objective-C 使用，这也是成立的。

让我们看一个快速示例。显然，熊受到惊吓时会咳嗽。所以在这个示例中，你为 Bearable 协议创建一个可选的 cough 方法：

