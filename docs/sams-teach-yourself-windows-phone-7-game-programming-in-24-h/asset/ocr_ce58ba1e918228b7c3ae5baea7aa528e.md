FIGURE 15.3 Animated dragon used to demo OrbitalMovement and FrameBounce.

![](bbox=[0.32, 0.125, 0.82, 0.49])

As of the preceding hour, we had an updated Draw() that handles sprite frame animation like so:

```
```
foreach (Sprite spr in objects)
{
    spr.Animate(); // /mods
    spr.Animate(gameTime.ElapsedGameTime.Milliseconds); //frames
    spr.Draw();
}
```
```

The second line in the method, the second call to Animate(), can now be removed, after FrameLoop or FrameBounce has been added as an animation. But if you do remove that line, you must be sure to add FrameLoop or FrameBounce (or some variation thereof) to the animation list after a sprite has been created. For instance:

```
```
//create dragon sprite
dragon = new Sprite(Content, spriteBatch);
dragon.Load("dragon");
dragon.animations.Add(new FrameLoop(48, 56, 48, 1));
```
```

# Animation Mods Demo

We need a complete example to demonstrate how the new improvements to the animation system work. Figure 15.4 shows the final output of the demo for this hour. On the left is the swordsman character animated with FrameLoop and ThrobBounce.