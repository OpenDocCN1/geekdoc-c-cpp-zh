```
let texture = SKTexture(imageNamed: "ball_\(type)")
super.init(texture: texture,
color: SKColor.clearColor(), size: texture.size())
physicsBody = SKPhysicsBody(circleOfRadius: texture.size().width/2)
physicsBody?.dynamic = false
physicsBody?.categoryBitMask = Collider.BALL
physicsBody?.collisionBitMask = Collider.HERO
physicsBody?.contactTestBitMask = Collider.HERO
}

public required init?(coder aDecoder: NSCoder) {
fatalError("init(coder:) has not been implemented")
}
}
```

Here we are defining a Ball class, which inherits from an SKSpriteNode, so you know we are going to add a texture to our sprite.

We allow the users to initialize the ball by type. All they have to add to the initializer is a 1, 2, or 3. In other words, they could initialize the ball like so:

```
let ball = Ball(type: 2)
```

This will initialize an SKSpriteNode with a texture of ball_2.

We set a variable hit, so we know whether the ball has been hit. We don't want to count for a ball being hit twice. We will also have a variable to save the type of the ball if we need later.

Finally, we initialize this sprite using the super class. We pass in the texture we generated from the xcassets, we set the color to be clear (a .png is clear), and the size of the sprite is the same size as the texture so we can just use texture.size(). Interestingly enough, SKSpriteNode uses .size and textures use .size().

The next four lines define the physics body of the sprite. We have to initialize a physics body for our sprite, and we'll do it with the initializer circleOfRadius. Since radius is half the width (or diameter) of a circle, we can just grab the size().width of the textures and divide by 2. This will obviously give us the radius. Since the balls will be stationary while the main ball bounces around, we will set dynamic to false. A nondynamic physics body is called a static body. It cannot be moved and things will bounce off of it.

We set the category bit mask to BALL in order to say “This is a ball.”

We set the collision bit mask to HERO to say “This ball should collide with objects assigned to the category bit mask of HERO.”

We set the contact bit mask to HERO to say “This ball should be tested for collision with objects assigned to the category bit mask of HERO.”

When creating something that subclasses an SKSpriteNode, we must use a required init in the class; otherwise, we’ll get an error. Xcode will automatically generate that required init for you.

That's all for this small bit of code. The next step is to write the level generation for the