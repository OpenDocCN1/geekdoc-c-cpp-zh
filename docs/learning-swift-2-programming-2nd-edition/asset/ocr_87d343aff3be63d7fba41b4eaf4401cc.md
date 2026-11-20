BallManager.

# The BallManager Level Generator

Open up your BallManager.swift with your BallManager class in there. Make sure that you import SpriteKit in each of these files. It usually is not necessary to import Foundation, but it isn’t going to hurt anything to have that import statement in there. At this point this is what your BallManager class should look like:

```
import SpriteKit

class BallManager {
}
```

The first step for your BallManager class is to load the level data. Let’s create some global variables that we’ll need in order to store things like the level data and the current level.

Click here to view code image

```
public var balls = [Ball]()
private var levels = [[String]]()
private var mainBall:SKSpriteNode!
public var currentLevel = 0
```

Here we define an array to hold all the balls. The array holds things of type Ball. We define an array to hold the level data. This is an array that holds an array that holds strings. We hold a reference to the main ball that gets dropped from the top. We hold a reference to the current level. Since we are going to be moving to the next level after all the balls disappear, we need to keep track of the current level. Before we create the method for creating the level, let’s write an initializer to load our level data from our info.plist file. Add this to your BallManager class:

Click here to view code image

```
init() {
    levels = NSBundle
        .mainBundle()
        .objectForInfoDictionaryKey("Levels") as! [[String]]
}
```

This method simply initializes our BallManager class and grabs the level data from the info.plist and assigns it to the levels variable.

Let’s write the whole method for creating the level, which is a good 31 lines of code. We’ll go through it one line at a time.

Click here to view code image

```
public func loadLevel(scene:SKScene) {
    if levels.count == currentLevel {
        print("You win the game")
    }
    let spaceBetween:CGFloat = 1.5
    //next lines are to get the ball in the center X
    let ballsPerRow = levels[0][0].characters.split{$0 == ","}.map(String.init).count
    let tempBall = Ball(type: 1)
```