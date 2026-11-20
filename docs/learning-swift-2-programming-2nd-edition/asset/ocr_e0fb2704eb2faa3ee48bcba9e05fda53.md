make sure that you have the utilities column open and select the third icon, which shows sizing handles (see Figure 5.6).

![](bbox=[0.25, 0.09, 0.75, 0.14])

# Figure 5.6 Sizing icon

When you select that icon, you will see that one of the parameters you can edit is the size of the scene. It is currently set to 1024*768. If you change the height to 767 and run the app again, you will notice that it did in fact change the size of the scene. We print out the size of the scene and the size of the view, and the size of the scene now reads (1024.0, 767.0). You were able to change the size of the scene through this editor. The reason this works is that we did not choose ResizeFill as our scale mode. All the other scale modes will not change the size of the scene, but ResizeFill does.

The other way to change the size of the scene is to do it programmatically. Go into your GameScene.swift. In your GameScene you will notice a method called didMoveToView. In our GameViewController.swift we present this scene by calling skView.presentScene. Immediately after presentScene is called and the scene is presented, didMoveToView gets called. In this method we can change the size of the scene. We changed the size of our scene in our sks file. We can also change the size of the scene in our GameViewController.swift right before we present the scene. The best place to do this would be before we present the scene so that no extra calculation needs to take place. In your GameViewController.swift right before the line that presents the scene, add the following code:

Click here to view code image

```
scene.size = CGSize(width: 1024, height: 766)
```

The size of the scene uses a CGSize. A CGSize is built specifically for this purpose of providing a width and a height in one object. You will notice that we use a lot of CG classes when using SpriteKit. For example, when you set the values of CGSize, by default it takes two CGfloats. However, CGSize also has initializers for Int and Double. This makes it easy to write

Click here to view code image

```
scene.size = CGSize(width: 1024, height: 766)
```

instead of

Click here to view code image

```
scene.size = CGSize(width: CGFloat(1024), height: CGfloat(766))
```

SpriteKit didn't always have all these niceties built in. When Swift first came out, the width and height of CGSize needed to be a CGfloat, so your game was one enormous conversion-fest Ints to CGfloats, Doubles to CGfloats, and everything to CGfloats.