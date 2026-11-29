```
//load the archer
archer = new Sprite(ref game);
archer.Image = game.LoadBitmap("archer_attack.png");
archer.Size = new Size(96, 96);
archer.Columns = 10;
archer.TotalFrames = 80;
archer.AnimationRate = 20;
archer.Position = new PointF(360, 500);
archer.AnimateDirection = Sprite.AnimateDir.NONE;
```

```
//load the arrow
arrow = new Sprite(ref game);
arrow.Image = game.LoadBitmap("arrow.png");
arrow.Size = new Size(32, 32);
arrow.TotalFrames = 1;
arrow.Velocity = new PointF(0, -12.0f);
arrow.Alive = false;
```

```
//load the zombie
zombie = new Sprite(ref game);
zombie.Image = game.LoadBitmap("zombie_walk.png");
zombie.Size = new Size(96, 96);
zombie.Columns = 8;
zombie.TotalFrames = 64;
zombie.Position = new PointF(100, 10);
zombie.Velocity = new PointF(-2.0f, 0);
zombie.AnimationRate = 10;
```

```
//load the spider
spider = new Sprite(ref game);
spider.Image = game.LoadBitmap("redspiderwalking.png");
spider.Size = new Size(96, 96);
spider.Columns = 8;
spider.TotalFrames = 64;
spider.Position = new PointF(500, 80);
spider.Velocity = new PointF(3.0f, 0);
spider.AnimationRate = 20;
```

```
//load the dragon
dragon = new Sprite(ref game);
```