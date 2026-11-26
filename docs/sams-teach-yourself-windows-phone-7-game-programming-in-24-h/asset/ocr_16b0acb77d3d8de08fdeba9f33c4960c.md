```
```
//allow ship to collect energy satellite
if (obj.scale >= 1.0f && obj.name == "satellite")
{
    //when large, cause satellites to seek the ship
    obj.Attract(ship);
}

//reset satellite to white when seeking ship
obj.color = Color.White;

if (look for collision with ship
    if (game.RadialCollision(obj.position, ship.position,
    obj.size.X, 40))
{
    obj.alive = false;
    energy += obj.scale * 4;
    if (energy > 200) energy = 200;
}
}

if (obj.captured)
{
    //only attract when object is near the black hole
    if (game.RadialCollision(obj.position,
    blackHole.position, obj.size.X, 500))
    {
    obj.Attract(blackHole);

    //touching the outer edges of the black hole?
    if (game.RadialCollision(obj.position,
    blackHole.position, obj.size.X, 120))
    {
    //turn red when going through inner gravity well
    obj.color = Color.Red;

    if (obj.name == "satellite")
    {
    obj.scale += 0.1f;
    if (obj.scale > 5.0f) obj.scale = 5.0f;
    energy += 0.1f;
    if (energy > 200) energy = 200;
    }
    }

    obj.Attract(superCore);

    //object is caught by the black hole
    if (game.RadialCollision(obj.position,
    superCore.position, 16, 60))
    {
    obj.captured = true;
    //set a lifetime delay once captured
    obj.lifeTime = 3000;
    obj.startTime = (int)gameTime.TotalGameTime.
    TotalMilliseconds;
    //cause object to spin around the black hole
    OrbitalMovement ain1 = new OrbitalMovement(
    blackHole.position, 10 + rand.Next(40),
    obj.rotation, -90f);
    }
}
```
```