
portion between the view planes will be rendered. The values describe how far in front of the camera each plane is and must be positive with the far plane greater than the near plane.

Instead of creating a View matrix that is altered in each Update, I have chosen to track some variables of the camera — distance, rotation, and elevation. Keeping these “ingredients” apart makes it easier to change and “bake” the View matrix at the end. The rotation of the camera is controlled with the left/right arrow keys, and the up/down arrow keys control the distance or zoom of the camera. The [Page Up]/[Page Down] keys control the elevation, or a rotation around the X-axis.

The UpdateView method creates the final View matrix, using the Matrix.CreateLookAt method, which requires three vectors to describe the camera’s orientation. The first Vector is the position of the camera, and the second Vector is the target. Together they establish the direction the camera is facing. The third Vector describes the up direction for the camera; changing this value would have the effect of rolling the camera over or holding it upside down.

In this example, the camera is looking at the center with a constant up direction, and only the position is changing. The order in which you bake the position is important. If you did the rotation before the elevation, you would need to calculate a new normal to rotate the elevation around since you would no longer be perpendicular to the X-axis. It can be done, but keeping the ingredients separate keeps the math simple and allows you to follow the ISROT rule.

If you play with the camera and rotate the elevation past ½ (the “top” point), it will flip the scene. What’s actually happening is the pos.z value is negative when the elevation is greater than ½, and this changes the up direction of the camera. However, you do not want to change the up Vector when the camera is at a negative pos.z value, since that is possible through the rotation value as well.

I had this exact problem when working on IncaBlocks. I don’t know if my fix counts as a solution — I limited the elevation to less than ½. This allowed the pos.z value to be negative only through changes in rotation. Sometimes it’s worth asking if the player really needs to be able to move the camera in odd ways!

## Using ref and out Parameters in XNA

The code that applied the Transform matrix to the position vector may appear odd or unsafe if studied in detail:

```
Vector3.Transform(ref pos, ref transform, out pos);
```

The ref and out parameters in C# indicate to pass the parameters by reference instead of the default by value (recall that Vector and Matrix are structs, not classes). Since the pos Vector is both the input and output value, there is the chance that the Vector3.Transform would alter the pos Vector before completing the transform, and the result would be incorrect. This is not the case, however, and the by reference methods in XNA allow using the same variable for the input and output.

Passing by reference allows making a copy of the parameters and will be better performance-wise. While you shouldn’t focus too much on premature performance optimizations, it doesn’t hurt to use good practices along the way. Think of this as like using StringBuilder instead of raw string concatenation when you know you will be joining a lot of strings.

## Follow Camera

Although a follow camera is really just a variation on a normal camera, it is so common in 3D games that it’s worth mentioning here. A follow camera is a camera that follows another object in the game and typically does not handle input directly from the player. An example is a third-person shooter, where the camera is positioned behind the player and faces in the direction the player is looking:

Here is a follow camera that follows the orbiting diamond from the previous example:

```
public class Camera {
    public Matrix Projection;
    public Matrix View;
    public Matrix World;

    Vector3 startPos;
    Vector3 startTarget;
    Vector3 startUp;

    public Camera() {
        World = Matrix.Identity;
        Projection = Matrix.CreatePerspectiveFieldOfView(
            MathHelper.PiOver2, 1f, 1f, 10f);

        startPos = new Vector3(1.5f, 1.5f, 1f);
        startTarget = new Vector3(-1f, -1f, -1f);
        startUp = Vector3.Up;
    }

    public void Update(float scale, float distance, float rotation,
        Vector3 axis) {
        Matrix transform = Matrix.Identity
            * Matrix.CreateScale(scale)
            * Matrix.CreateTranslation(0f, distance, 0f)
            * Matrix.CreateFromAxisAngle(axis, rotation);

        Vector3 pos = Vector3.Transform(startPos, transform);
        Vector3 tar = Vector3.Transform(startTarget, transform);
        Vector3 up = Vector3.Transform(startUp, transform);

        View = Matrix.CreateLookAt(pos, tar, up);
    }
}
```

The complete game code is available for download in the example solution as part of the “3_Follow_Camera” project.

The game produces the screen shown in Figure 7:

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_21_0.png)

### Figure 7

This camera keeps three private fields as “ingredients” that describe where the camera should be positioned and facing relative to the object that it is following. If using a 3D model from a 3D design program, it’s common that these vectors are set in the model data as a special object. The View matrix is created by applying the same matrix transform to the position, target, and up Vectors as the target object. Indeed, the Transform matrix for the orbiting diamond is nearly identical to the camera transform.

```
Matrix satellite = Matrix.Identity
    * Matrix.CreateScale(orbitScale)
    * Matrix.CreateRotationY(orbitSpin)
    * Matrix.CreateTranslation(0f, orbitDistance, 0f)
    * Matrix.CreateFromAxisAngle(orbitAxis, orbitRotation);
```

## ViewPorts

Many games need more than one camera. Multiplayer games often include a split-screen option to support two or more players on the same screen. Inca Blocks requires four cameras during the game play to show the board, current piece, available pieces, and the player’s Xbox Live Avatar. The ViewPort structure is designed to make this task a breeze.

In simple terms, a ViewPort is a window inside the game’s main window. In full terms, it is the dimensions of a render-target surface onto which 3D volume projects. A ViewPort is defined by Height, Width, X, and Y values in 2D screen space. When the GraphicsDevice is set to the ViewPort, all 3D rendering takes place within the bounds of the ViewPort, and any objects outside the ViewPort are not rendered.

To demonstrate ViewPorts in action, I've modified the prior scene to use both the normal camera and the follow camera. In the game's Initialize method, I've added the following lines to set up the viewports added to the GameMain class:

```
graphics.PreferredBackBufferHeight = 450;
graphics.PreferredBackBufferWidth = 900;
graphics.ApplyChanges();

followCamera = new FollowCamera();
camera = new Camera();

viewLeft = new Viewport() {
    Height = 450,
    Width = 450,
    X = 0,
    Y = 0
};

viewRight = new Viewport() {
    Height = 450,
    Width = 450,
    X = 450,
    Y = 0
};

viewFull = graphics.GraphicsDevice.Viewport;
```

The first change is doubling the screen width to fit the two ViewPorts on screen. Then I set up both cameras and ViewPorts for the left and right sides of the screen. Finally, I save the current ViewPort, which is the full screen, so that it can be referenced as well when clearing the screen between frames.

The Draw method now uses these cameras and ViewPorts:

```
protected override void Draw(GameTime gameTime) {
    graphics.GraphicsDevice.Viewport = viewFull;
    graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
    graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
        graphics.GraphicsDevice, VertexPositionColor.VertexElements);

    graphics.GraphicsDevice.Viewport = viewLeft;
    DrawScene(camera);

    graphics.GraphicsDevice.Viewport = viewRight;
    DrawScene(followCamera);

    base.Draw(gameTime);
}
