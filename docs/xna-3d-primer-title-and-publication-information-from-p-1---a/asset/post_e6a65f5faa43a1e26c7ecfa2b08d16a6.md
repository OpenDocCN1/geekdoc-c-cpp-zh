
Michael C. Neel

## XNA 3D Primer

Wrox Blox

Wiley Publishing, Inc.

Updates, source code, and Wrox technical support at www.wrox.com

- Who Is This Book For? 1
- 3D Overview 2
- Basic 3D Math 4
  - Right-Hand Rule 4
  - Working with Matrices 5
  - Identity, Scale, Rotate, Orbit, Translate (ISROT) 6
  - Working with Vectors 7
  - Unit Vectors 10
  - Working with Quaternions 12
- Controlling the Camera 13
  - Basic Camera 13
  - Follow Camera 19
  - ViewPorts 20
  - BoundingFrustum 22
- 3D Models 23
  - Modeling Programs and Formats 23
  - Loading a Model 24
- Collision Detection 27
- Skeletal Animations 29
  - Extending the Content Pipeline 29
  - Manipulating Bones at Run Time 31
  - Using Model Animations 36
- About Michael C. Neel 39

## XNA 3D Primer

In early computer graphics, graphic adapters were 2D (two-dimensional) only. Games created a frame by setting pixel colors in the graphics adapter’s memory, then telling the graphics adapter to make the buffer active in a simple process called _frame buffering_. If a game was in 3D (three dimensions), it meant that the programmers wrote 3D-to-2D conversion methods, sometimes in C, often in Assembly, to generate 2D frames from 3D sources.

Fortunately, it’s no longer 1980, and graphics adapter advancements include processing 3D images. With XNA, it’s possible to write high-performance 3D games in managed code that will run on a Windows PC and Xbox 360. 3D game development has never been easier, but that doesn’t mean it is easy. Learning the terms and concepts in 3D graphics programming should qualify as a foreign language credit.

## Who Is This Book For?

This Wrox Blox is an introduction to 3D game programming with XNA, but it is not an introduction to XNA. You should be familiar with the basics of XNA (working through a few tutorials at `http://creators.xna.com` should be sufficient) and also be comfortable with C# and .NET 3.5.

Although this Wrox Blox covers the concepts of 3D at a high level, it does not dive into details such as calculating vector cross-products. The focus is on the methods in the XNA Framework and when you should use them. This is a primer on the world of 3D programming, but you may need to explore some areas more deeply if you intend to complete a fully working 3D game. Hopefully, this Wrox Blox will have provided you with enough tools to learn what you don’t know.

## 3D Overview

In XNA the basic steps to using 3D content in your game are:

- Loading or creating the model
- Setting up the camera
- Configuring the graphics device
- Configuring the basic effect (or _shader_)
- Rendering the result

A simple example of a game rendering a 3D object is as follows:

```
public class GameMain : Microsoft.Xna.Framework.Game {
    GraphicsDeviceManager graphics;
    VertexPositionColor[] diamond;
    Matrix cameraProjection, cameraView;

    public GameMain() {
        graphics = new GraphicsDeviceManager(this);
    }

    protected override void Initialize() {
        graphics.PreferredBackBufferHeight = 450;
        graphics.PreferredBackBufferWidth = 450;
        graphics.ApplyChanges();

        cameraProjection = Matrix.CreatePerspectiveFieldOfView(
            MathHelper.PiOver2, 1f, 1f, 10000f);

        cameraView = Matrix.CreateLookAt(
            new Vector3(0, 0, 4), Vector3.Zero, Vector3.Up);

        base.Initialize();
    }

    protected override void LoadContent() {
        diamond = new VertexPositionColor[] {
            new VertexPositionColor(new Vector3(0, 0, 1), Color.Red),
            new VertexPositionColor(new Vector3(-1, 0, 0), Color.Green),
            new VertexPositionColor(new Vector3(0, 1, 0), Color.Blue),
            new VertexPositionColor(new Vector3(0, 0, -1), Color.Red),
            new VertexPositionColor(new Vector3(0, 0, 1), Color.Green),
            new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
            new VertexPositionColor(new Vector3(0, 0, 1), Color.Red),
            new VertexPositionColor(new Vector3(0, -1, 0), Color.Green),
            new VertexPositionColor(new Vector3(-1, 0, 0), Color.Blue),
            new VertexPositionColor(new Vector3(0, 0, -1), Color.Red),
            new VertexPositionColor(new Vector3(0, -1, 0), Color.Green),
            new VertexPositionColor(new Vector3(1, 0, 0), Color.Blue),
        };
    }

    protected override void Update(GameTime gameTime) {
        KeyboardState keys = Keyboard.GetState();
        if (keys.IsKeyDown(Keys.Escape))
            this.Exit();
        base.Update(gameTime);
    }

    protected override void Draw(GameTime gameTime) {
        graphics.GraphicsDevice.Clear(Color.CornflowerBlue);
        graphics.GraphicsDevice.VertexDeclaration = new VertexDeclaration(
            graphics.GraphicsDevice, VertexPositionColor.VertexElements);
        BasicEffect effect = new BasicEffect(graphics.GraphicsDevice, null);
        effect.VertexColorEnabled = true;
        effect.Projection = cameraProjection;
        effect.View = cameraView;
        effect.World = Matrix.Identity;
        effect.Begin();
        foreach (EffectPass pass in effect.CurrentTechnique.Passes) {
            pass.Begin();
            effect.GraphicsDevice.DrawUserPrimitives<VertexPositionColor>(
                PrimitiveType.TriangleStrip, diamond, 0, diamond.Length - 2);
            pass.End();
        }
        effect.End();
        base.Draw(gameTime);
    }
}
```

This code is available for download in the example solution as part of the “1_3D_Overview” project.

The class starts by creating a GraphicsDeviceManager, which provides access to the video card. In Initialize, the PreferredBackBufferHeight and PreferredBackBufferWidth properties are set to the desired window height and width, respectively. The next lines describe the camera, which is covered in detail later, but for now, know that the projection is the lens of the camera and the view is the position and orientation.

In LoadContent you create a simple list of vertices with color information. A vertex is a point on a polygon, and in this case, it is a polygon of a three-dimensional diamond. It is common in 3D programming to refer to a vertex collection as a mesh. A model refers to a mesh or collection of meshes with color or texture data, and possibly animation data as well.

In the Draw method, setting the VertexDeclaration tells the GraphicsDevice what type of data is being sent. Before the data can be displayed, a basicEffect shader is configured.

A shader is code that will run on the GPU of the graphics adapter, saving the CPU for other tasks such as physics calculations, input handling, artificial intelligence, and so on. Shaders for XNA are written in High-Level Shader Language (HLSL), which is similar to C. Shaders commonly have the extension .fx.

At a glance, shaders fall into two types — vertex shaders and pixel shaders. A *vertex shader* applies transformations to the vertices being rendered such as changing their position, and a *pixel shader* processes color information to determine the color of the pixels on screen. Shaders are covered in greater detail in the animation section; for now, just know that `BasicEffect` is a vertex and pixel shader included with the XNA Framework.

The location of our diamond on screen is determined by the *Projection*, *View*, and *World* matrices set on *effect*. The projection and view matrices come from our camera, and the *World* matrix is how the model space maps to world space. Use this matrix to adjust a mesh or model to world space, such as scaling up a model that was too small compared to the other models in the game.

All of this comes together to produce the rather boring screen shown in Figure 1.

![](img/dc79582c2d2af2784bec0b2ba4dcfa40_5_0.png)

## Basic 3D Math

Before I can improve upon the first example, I must cover some 3D math. Please stay with me — I promise this won't be like that college calculus class with the evil professor who lived to fail students!

### Right-Hand Rule

The coordinate system used in XNA 3D follows the *Right-Hand Rule*. This is a simple mnemonic to remember which direction is positive in 3D space. To use this mnemonic, hold your right hand so that you are looking at your palm. Make a fist and extend your thumb to the right, index finger up, and middle finger straight so that it is pointing directly at you. Your fingers are now pointing in the positive directions of each axis.
