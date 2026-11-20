```
import Foundation
@objc protocol Bearable {
    @objc func growl()
    optional func cough() -> String //Apparently bears cough when they are scared.
}
class Bear:Bearable {
    @objc var name = "Black Bear"
    @objc func growl() {
        print("Growllll!!!!!")
    }
}
class Forest {
    @objc var bear:Bearable?
    @objc func scareBears() {
        if let cough = bear?.cough?() {
            print(cough)
        } else {
            print("bear was scared")
        }
    }
}
var forest = Forest()
forest.scareBears()
```