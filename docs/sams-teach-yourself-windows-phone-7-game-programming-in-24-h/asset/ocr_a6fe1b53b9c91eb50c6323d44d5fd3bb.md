cosine(). Figure 8.6 shows a before-and-after result of an object (represented with just two points, which might be a line). The points are scaled by a factor of 0.5 (50%), resulting in the new positions shown.

![](bbox=[0.08, 0.2, 0.9, 0.43])

In our previous example on rotation, the scale factor was hard-coded in the Sprite.Draw() method like so:

```
```csharp
public void Draw()
{
    Vector2 origin = new Vector2(image.Width / 2, image.Height / 2);
    float scale = 1.0f;
    p_spriteBatch.Draw(image, position, null, color, rotation,
        origin, scale, SpriteEffects.None, 0.0f);
}
```
```

We need to delete this out of Draw() and add a new variable to the class's public declaration, with a new initializer in the constructor.

```
```csharp
private ContentManager p_content;
private SpriteBatch p_spriteBatch;
public Texture2D image;
public Vector2 position;
public Vector2 velocityLinear;
public float rotation;
public float rotationVelocity;
public float rotationAngular;
public Vector2 scale;
public Sprite(ContentManager content, SpriteBatch spriteBatch)
{
    p_content = content;
    p_spriteBatch = spriteBatch;
    image = null;
}
```
```