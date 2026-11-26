```
```csharp
blackHole.scale = 1.0f;
blackHole.mass = 100;

asteroid = new MassiveObject(game.Content,
    game.spriteBatch);
asteroid.Load("asteroid");
asteroid.columns = 8;
asteroid.totalFrames = 64;
asteroid.frameSize = new Vector2(60, 60);
asteroid.radius = 80;
asteroid.animations.Add(new OrbitalMovement(
    new Vector2(400, 240), 80, 0, 0.08f));
asteroid.scale = 0.5f;

plasma = new MassiveObject(game.Content,
    game.spriteBatch);
plasma.Load("plasma32");
plasma.Position = new Vector2(200, 240);
plasma.mass = 1;
plasma.velocityLinear = new Vector2(1.0f, 7.0f);
}
```
```

```
```csharp
public void Update(TouchLocation touch, GameTime gameTime)
{
    int time = gameTime.ElapsedGameTime.Milliseconds;

    blackHole.Update(gameTime);
    blackHole.Rotate();

    asteroid.angle += 0.001f;
    asteroid.Update(gameTime);
    asteroid.Rotate();
    asteroid.Animate(time);
    asteroid.Animate();

    plasma.Update(gameTime);
    plasma.Rotate();
    plasma.Animate();

    if (plasma.captured)
    {
        plasma.Attract(blackHole);

        if (game.RadialCollision(plasma, blackHole))
        {
            plasma.captured = true;
            OrbitalMovement anim1 = new OrbitalMovement(
                blackHole.position, 20 + rand.Next(20),
                plasma.rotation, 0.8f);
            plasma.animations.Add(anim1);
            CycleColorBounce anim2 = new CycleColorBounce(
                5, 0f, 0.9f);
            plasma.animations.Add(anim2);
        }
    }
}
```
```

```
```csharp
public void Draw(GameTime gameTime)
{
```
```