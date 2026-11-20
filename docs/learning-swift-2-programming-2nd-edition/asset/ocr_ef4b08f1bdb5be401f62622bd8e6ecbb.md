game removes the balls you’ve hit and moves on. Let’s get started.

# Creating the Project

To create this project, open up Xcode and select File, New, Project. Select the Game template and click Next. Give the project a name; I chose Bouncy Balls. Make sure the language is set to Swift, the Game Technology is set to SpriteKit, and the Devices option is set to Universal, and click Next.

Xcode will ask you to save your game somewhere. Choose a location and click Create. You are presented with the same SpriteKit files as before. The first thing you’ll want to do is make this game a landscape game. By default, you should be on the project page, on the General tab, and you should see Deployment Info. If not, select the project name in the file explorer and choose the General tab and look under Deployment Info.

Under Deployment Info, unselect Portrait and make sure that Landscape Left and Landscape Right are selected.

The next step is to erase all the default game code. Open up GameScene.swift and then erase all the code and make it look like this:

Click here to view code image

```
class GameScene: SKScene {
override func didMoveToView(view: SKView) {
}
override func touchesBegan(touches: Set<UITouch>, withEvent event: UIEvent?) {
}
override func update(currentTime: CFTimeInterval) {
}
}
```

Congrats—you now have a beautiful blank game. Change that background to white and put this app directly on the app store and label it “Flashlight.” I’m kidding—don’t do that, that’s shameful, and we can do so much better.

# Adding the Assets

This game will have exactly four beautifully painted and hand-signed .pngs. Let’s just grab those assets and plop them in the asset library. You can grab the assets at http://imgur.com/a/14XCS.

Add those assets to the asset library as you’ve done in previous chapters. You can remove the spaceship from the xcassets library.

Your asset library should look like mine (see Figure 11.2).