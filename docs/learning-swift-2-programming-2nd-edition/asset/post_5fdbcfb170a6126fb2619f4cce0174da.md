
![](img/52b52307303d327153a75a69627fcdfc_202_0.png)

Figure 11.6 One little snafu

If you haven't noticed yet, the ball can get stuck in between the balls. The easy solution is to make the gap bigger. And to be honest, this can happen when users play your game harder than you expected and find some little bug where the ball can get stuck. It's best to plan ahead for this rare but possible bug. To fix this bug the easiest way I know how, we want to test whether the main ball has stopped moving. The physics body has a property called `resting` that will tell you whether the ball is currently in motion. The property is more complicated than that, but you can think of it as a ball that is done moving and interacting for now. Resting in physics simulation saves computation from unnecessarily being calculated when it isn't needed. Anyhow, if the main ball is resting, we can remove all the balls it has hit so far and move on. To do this, we have to constantly check whether the main ball is resting. We can use the `update` method for this. Let's write an `update` method in our `BallManager`:

[Click here to view code image](#)

```
public func update() {
    if mainBall != nil {
        if mainBall.physicsBody!.resting {
            removeHitBalls(false)
        }
    }
}
```

This method is again easy as pie. Our main ball may be `nil` because it may have been taken off the scene or it may have never existed yet, so we want to check whether the main ball is `nil`. If it is not `nil`, we can check whether that main ball is resting. If it is resting and hasn't been removed by the bottom cage, we can safely assume that the ball is stuck; we can remove the balls that have been hit so far and this will unstick the main ball. To call this method, we will need to update our `GameScene` class. Update the `update` method of your `GameScene` class to be as follows:

[Click here to view code image](#)

```
override func update(currentTime: CFTimeInterval) {
    ballManager.update()
}
```

Now if our main ball gets stuck, we can unstick it by checking whether it is resting. If it is resting, we will clear the balls we’ve hit so far. This effect is really neat to watch happen; it has a little delay so it looks as though we are really thinking about whether we want to help you with your problem.

At this point we have a fully functioning game. The best part is that we already wrote in the next-level generation. Test the game out and try and beat the level. With some additional properties thrown in and some time, you can probably design a much better level than I did. After you remove all the balls from the scene by hitting them, the next level will appear. It will continue to generate new levels as long as you have them available in your info.plist.

## Summary

In this chapter you learned how to write a SpriteKit physics game using the available physics library built directly into SpriteKit. Thankfully, this library is a piece of cake to use and will allow you to make some truly remarkable games.

You learned about game management and making games that have multiple levels to play. You learned about solving bugs that you may encounter when your users play your game harder than you had imagined.

Take this game and modify it as much as you can. Here are some things you can try to spice it up:

- Make the balls disappear when they are hit.
- Make the balls fall when hit, instead of disappearing.
- Make hitting different color balls do different things. Maybe the yellow one reverses gravity.
- Go have fun and make a high-score board and release this app to the app store.
- Make a limited number of balls available and show those numbers on the screen with an SKLabelNode.

## 12. Making Apps with UIKit

Apple has two major kits available in its library: UIKit and AppKit. AppKit is for desktop applications, and UIKit is for iOS applications. In this chapter you are going to explore UIKit and take a look at how to build a common application.

Thanks to the Storyboard, size classes, and constraints, automatically laying out your application is super-easy.

### Application Types

Each app gets a Storyboard, which is named main.storyboard. This file is a graphical (not code) way of writing the user interface for your application. In this chapter you’ll learn how to implement common user interface designs using Swift. Let’s get started by creating a new project. Select File, New, Project. At this point you should be presented with a screen that looks like the one shown in Figure 12.1. The following sections describe the application types shown in this figure.

![](img/52b52307303d327153a75a69627fcdfc_204_0.png)

Figure 12.1 Choosing your application starting point

### Single-View Applications

Choose a single-view application to get started with our timer app. We will build a timer app that tracks your study sessions. You should probably study for at least 5 minutes at a time. When that time is up, we log that study session and you can start another one. We’ll also keep track of things on your Apple Watch using WatchKit.

Give this project a name and make sure that the language is set to Swift and the device is set to universal. We’ll call this app StudySessions. Click Next. Xcode will ask you to save your project somewhere, so choose wisely and click Create.

The first thing you want to do is make sure that this app runs only in portrait mode.

We now are presented with the default project setup for a Single View Application. You have your Storyboard for graphically laying out your project. You have your view controller for controlling the code in your Storyboard, and you have a bunch of other files that aren't important at the moment. For now we'll focus on the Storyboard and the `ViewController.swift`. How are they connected? Let's find out.

Open up the Storyboard by clicking it one time. You'll see a view controller with an arrow pointing toward it. That right-pointing arrow means that this view is the view the user will see when starting your app. If you click in the middle of the view, you should see three symbols appear at the top of that view. You will see a yellow circle with a white square in the middle and two orange symbols. Let's concern ourselves only with the yellow circle with the white square. This white square represents a view in your app. You have one view, hence the name Single View Application. There has to be some sort of code that will control this view, some code that makes sure that when you click on stuff, things happen. That code is called the view controller, and just like it sounds, it controls the view. To see the view controller that is controlling this view, click on that yellow circle with the white square in the middle. When you hover over it, you see the words “View Controller” in the third column (the utilities column). If you can’t see the third column, press Command-Option-0, which toggles its visibility. In that utilities column, you should see the identity inspector; if you can’t see it, press Command-Option-3. In the identity inspector you should see that a custom class is assigned to your view controller. In this case it is the `ViewController` class. Next to the word “ViewController” you should see a right-pointing arrow (see Figure 12.2). Click that arrow and it takes you to the corresponding `ViewController` class.

![](img/52b52307303d327153a75a69627fcdfc_205_0.png)

Figure 12.2 The `ViewController` custom class

That is the relationship from the view to the view controller. The view is controlled by code, and you can connect the two with the view controller. Control the view with the view controller. Control any view with a view controller. Biff, bam, boom.

For our app we want to make a study app so that people can break their study sessions into blocks of time.

In the end when your study session is over, it will be logged in the bottom portion, which is a table of study sessions. Notice we also have that nice perfectly round border for the button. When the study session is going, the button turns red and changes the text to
