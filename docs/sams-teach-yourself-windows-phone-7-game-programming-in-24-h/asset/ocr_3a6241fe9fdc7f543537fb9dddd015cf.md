![](bbox=[0.137, 0.122, 0.725, 0.355])

FIGURE 8.7 Scaling a sprite up to 5x the normal size.

# LISTING 8.3 Source code for the updated Sprite class with new scaling abilities.

```
public class Sprite
{
    private ContentManager p_content;
    private SpriteBatch p_spriteBatch;
    public Texture2D image;
    public Vector2 position;
    public Vector2 velocity=Vector2.Zero;
    public float rotation;
    public float rotationVelocity;
    public float rotationAngular;
    public Vector2 scaleVE;

    public Sprite(ContentManager content, SpriteBatch spriteBatch)
    {
        p_content = content;
        p_spriteBatch = spriteBatch;
        image = null;
        position = Vector2.Zero;
        velocity = Vector2.Zero;
        color = Color.White;
        rotation = 0.0f;
        rotationAngular = 0.0f;
        scaleVE = new Vector2(1.0f);
    }

    public float scale
    {
        get { return scaleVE.X; }
        set
        {
            scaleVE.X = value;
            scaleVE.Y = value;
        }
    }

    public bool Load(string assetName)
    {
        try
```