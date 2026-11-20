```
}
var speakers:[protocol<Powered, Audible>] = []
for n in 1..10 {
    speakers.append(Speaker ())
}
func turnUpAllSpeakers () {
    for speaker in speakers {
        turnUpSpeaker(speaker)
    }
}
func turnDownAllSpeakers () {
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
turnUpAllSpeakers ()
```

Before I explain anything else, I want to point out some really interesting information. There is a protocol called `Printable`, which allows you to output the textual representation of your type. To adopt `Printable`, you must add a description getter to your class. This does not make your class textual output go out to `print()`. There is also a protocol called `DebugPrintable`, which does the same sort of stuff as `Printable` but is made strictly for debugging purposes. This protocol also *does not* print to the `print()` output. The only way (as far as I know) to override the output of the `print()` representation of the class is to inherit from `NSObject` and create a description method that returns a `String`. You output the description to that function, and `print()` prints your custom output. Remember, though, that there is no base class in Swift, as there is in JavaScript, Java, and tons of other programming languages. You are not inheriting a description from a grand base class; it just happens to be associated with that class. Also, to use `NSObject` make sure you import UIKit or something similar.

The class `Speaker` adopts two protocols: `Powered` and `Audible`. The protocol composition happens in two places. You declare an array that takes only types that adopt those two protocols. You also create a `turnUpSpeaker` method, which takes the temporary protocol, which is made up of the two protocols. Luckily, the `Speaker` class fits the requirements just right, and you can pass in a `Speaker`. You provide `Speaker` with a way to turn on and off and a way to turn the volume up and down. You provide a max volume so you don't exceed that volume, and you check to make sure the speaker is on before you turn it on. You create ten speakers in a loop, using the `range` operator.