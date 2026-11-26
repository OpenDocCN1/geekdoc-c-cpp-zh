
## LISTING 13.3 Source Code for the ClockHand Class

```
public class ClockHand : Animation
{
    public int direction;
    public ClockHand(int direction) //0 to 59
    {
        animating = true;
        this.direction = direction;
    }
    public override float ModifyRotation(float original)
    {
        float angle = (float)(direction / 60.0f) *
            (float)(2.0f * Math.PI);
        return angle;
    }
}
```

This class is on the simple side so it can be used for hours, minutes, and seconds. Assuming you supply the project with an arrow for the “clock hands,” the ClockHand.direction property represents the time value. For hours and seconds, this comes to a value from 0 to 59. For hours, we can use the same range by just multiplying hours by 5 (because 60 / 12 = 5). The time values are passed to ClockHand.direction at regular intervals in the program’s Update() method:

```
hours.direction = DateTime.Now.Hour * 5;
minutes.direction = DateTime.Now.Minute;
seconds.direction = DateTime.Now.Second;
```

Figure 13.2 shows the output of the Rotate/Scale Animation Demo, but we can just call it the “Clock Demo” for short. This example does scale the clock-hand sprites during initialization, but the scale factor is not being actively used in this example. Given the ease with which rotation was modified in this example, I’m sure you will see how easy scaling would be as well. The source code is found in Listing 13.4.

## LISTING 13.4 Source Code for the Clock Demo Program

```
public class Game1 : Microsoft.Xna.Framework.Game
{
    GraphicsDeviceManager graphics;
    SpriteBatch spriteBatch;
    Random rand;
    SpriteFont font;
    List<Sprite> objects;
    ClockHand hours, minutes, seconds;
    public Game1()
    {
        graphics = new GraphicsDeviceManager(this);
        Content.RootDirectory = "Content";
        TargetElapsedTime = TimeSpan.FromTicks(333333);
    }
    protected override void Initialize()
    {
        base.Initialize();
    }
    protected override void LoadContent()
    {
        rand = new Random();
        spriteBatch = new SpriteBatch(GraphicsDevice);
        font = Content.Load<SpriteFont>("WascoSans");

        objects = new List<Sprite>();
        Sprite clock = new Sprite(Content, spriteBatch);
        clock.Load("clock");
        clock.position = new Vector2(400, 240);
        objects.Add(clock);

        hours = new ClockHand(0);
        minutes = new ClockHand(0);
        seconds = new ClockHand(0);
        ..
        Sprite hourHand = new Sprite(Content, spriteBatch);
        hourHand.Load("arrow200");
        hourHand.position = new Vector2(400, 240);
        hourHand.origin = new Vector2(30, 199);
        hourHand.scale = new Vector2(1.5f, 0.7f);
        hourHand.color = new Color(250, 50, 250);
        hourHand.SetAnimation(hours);
        objects.Add(hourHand);

        Sprite minuteHand = new Sprite(Content, spriteBatch);
        minuteHand.Load("arrow200");
        minuteHand.position = new Vector2(400, 240);
        minuteHand.origin = new Vector2(30, 199);
        minuteHand.scale = new Vector2(1.0f, 0.5f);
        minuteHand.color = new Color(250, 100, 150);
        minuteHand.SetAnimation(minutes);
        objects.Add(minuteHand);

        Sprite secondHand = new Sprite(Content, spriteBatch);
        secondHand.Load("arrow200");
        secondHand.position = new Vector2(400, 240);
        secondHand.origin = new Vector2(30, 199);
        secondHand.scale = new Vector2(0.25f, 1.0f);
        secondHand.color = new Color(120, 80, 150);
        secondHand.SetAnimation(seconds);
        objects.Add(secondHand);
    }
    protected override void Update(GameTime gameTime)
    {
        if (GamePad.GetState(PlayerIndex.One).Buttons.Back ==
            ButtonState.Pressed)
            this.Exit();

        foreach (Sprite spr in objects)
        {
            spr.Rotate();
            spr.Move();
        }

        hours.direction = DateTime.Now.Hour * 5;
        minutes.direction = DateTime.Now.Minute;
        seconds.direction = DateTime.Now.Second;

        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime)
    {
        GraphicsDevice.Clear(Color.Black);
        spriteBatch.Begin();

        foreach (Sprite spr in objects)
        {
            spr.Animate();
            spr.Draw();
        }

        spriteBatch.DrawString(font, "Rotate/Scale Animation Demo",
            new Vector2(0, 0), Color.White);

        spriteBatch.End();
        base.Draw(gameTime);
    }
}
```

FIGURE 13.2 The Clock Demo actually shows how to use animation class that modifies rotation.

![](img/d41fcfb94f02022f7416ccf67661ae3f_202_0.png)

## Code Consistency

An interesting thing has happened since we started using the Animation class and all of its children. Have you noticed that much of the source code in our examples changes very little from one project to the next? Oh, there are often different variables in use, but LoadContent() seems to be where most of the code is being written at this point. Have you really noticed much of a change to Update() or Draw() in quite some time? This is a good sign! When standard code begins to remain unchanged, that means we have replaced the core logic of the program with a state-driven, property-based game engine. Sure, it’s a very, very simple game engine, but that is the path we are on now. The end result is some very solid code, easy to debug, easy to modify, easy to understand. Strive for this type of code in your own projects!

## Combining Multiple Animations

We have quite a bit of good animation code now with the ability to add new effects fairly easily using the techniques learned in the preceding two chapters. The next step is quite revolutionary: doing more than one animation at a time! The current animation system will apply a behavior to a game sprite using a single method, Sprite.SetAnimation(). This is going to be replaced with a more powerful mechanism that will support many animations stored in a list.

Although it is technically possible to remove an animation from the list, we’re not to be concerned with seldom-used features like that. Our sprite animation system currently supports just one animation, but it can be replaced at any time with the SetAnimation() method just mentioned. The same will be true when multiple animation support is added, because the list container will have public scope.

> Remember the 80/20 rule! Focus most of your efforts on writing code that will be used 80% of the time, not on features rarely used (unless you have time to kill).

## Sprite Class Modifications

## Try It Yourself

## Adding Multiple Animation Support

We need to make a few changes to the Sprite class to support multiple animations.

- 1. Remove the old Animation variable, p_animation, and replace it with a List:

```
//private Animation p_animation;
public List<Animation> animations;
```

- 2. Completely remove the SetAnimation() method, which is no longer used:

```
//public void SetAnimation(Animation animation)
//{
// p_animation = animation;
//}
```

- 3. Make the following changes to the Animate() method. This is the most dramatic change to the class required at this time, adding support for multiple animations. Now, when an animation has completed (by setting the animating property to false), it is actually removed!

```
public void Animate()
{
    if (Animations.Count == 0) return;
    foreach (Animation anim in animations)
    {
        if (anim.animating)
        {
            color = anim.ModifyColor(color);
            position = anim.ModifyPosition(position);
            rotation = anim.ModifyRotation(rotation);
            scaleV = anim.ModifyScale(scaleV);
        }
        else
        {
            animations.Remove(anim);
            return;
        }
    }
}
```

## New Animations

To support the upcoming example, here are a couple of new animations to examine. They are called Spin and Throb, affecting the rotation and scaling, respectively. First up is the Spin class, which does a 360-degree spin and then stops. Note that this class overrides only ModifyRotation(), but none of the other modification methods. The source code is found in Listing 13.5.

## LISTING 13.5 Source Code for the Spin Class

```
public class Spin : Animation
{
    private float angleDist, velocity;
    public Spin(float velocity)
    : base()
    {
        animating = true;
```
