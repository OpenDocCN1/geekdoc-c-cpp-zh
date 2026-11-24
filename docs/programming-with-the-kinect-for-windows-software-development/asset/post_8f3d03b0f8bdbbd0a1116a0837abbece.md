
```
public VertexPositionColor(Vector3 pos, Vector4 color)
{
    Position = pos;
    Color = color;
}

VertexDeclaration IVertexType.VertexDeclaration
{
    get { return VertexDeclaration; }
}

static VertexPositionColor()
{
    VertexElement[] elements = new VertexElement[]
    {
        new VertexElement(0, VertexElementFormat.Vector3,
        VertexElementUsage.Position, 0),
        new VertexElement(12, VertexElementFormat.Vector4,
        VertexElementUsage.Color, 0)
    };
    VertexDeclaration = new VertexDeclaration(elements);
}
}
```

This structure defines that a vertex (a 3D point) is composed of a position and a color. It also contains a VertexDeclaration object to describe the structure to XNA.

Using this structure, you can add a new class called Cube.cs:

```
using Microsoft.Xna.Framework;
using Microsoft.Xna.Framework.Graphics;

namespace KinectSaber
{
    public class Cube
    {
        BasicEffect basicEffect;
        GraphicsDevice device;

        public Cube(GraphicsDevice device)
        {
            this.device = device;
            World = Matrix.Identity;
            basicEffect = new BasicEffect(device);
            CreateBuffers();
        }
    }
}
```

```
private static readonly VertexPositionColor[] _vertices = new[]
{
    //Right
    new VertexPositionColor(new Vector3( 1, 1, -1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3( 1, -1, 1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3( 1, 0, -1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3( 1, 0, -1), Color.White.ToVector4()),
    //left
    new VertexPositionColor(new Vector3(-1, 1, -1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3(-1, 1, 1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3(-1, 0, -1), Color.White.ToVector4()),
    new VertexPositionColor(new Vector3(-1, 0, 1), Color.White.ToVector4())
};
```

```
static readonly int[] _indices = new[]
{
    0,1,2,
    2,1,3,

    4,5,6,
    6,5,7,

    5,1,0,
    5,4,1,

    7,3,2,
    7,6,3,

    4,3,1,
    4,6,3,

    5,0,2,
    5,7,2
};
```

```
private VertexBuffer _vb;
private IndexBuffer _ib;
```

```
public void CreateBuffers()
{
    _vb = new VertexBuffer(device, VertexPositionColor.VertexDeclaration,
        _vertices.Length, BufferUsage.None);
    _vb.SetData(_vertices);

    _ib = new IndexBuffer(device, IndexElementSize.ThirtyTwoBits,
        _indices.Length, BufferUsage.None);
    _ib.SetData(_indices);
}
```

```
public Matrix World { get; set; }
public Matrix View { get; set; }
public Matrix Projection { get; set; }
```

```
public void Draw()
{
    basicEffect.World = World;
    basicEffect.View = View;
    basicEffect.Projection = Projection;
    basicEffect.VertexColorEnabled = true;

    device.SetVertexBuffer(_vb);
    device.Indices = _ib;

    foreach (var pass in basicEffect.CurrentTechnique.Passes)
    {
        pass.Apply();

        device.DrawIndexedPrimitives(PrimitiveType.TriangleList, 0, 0,
            _vb.VertexCount, 0, _indices.Length / 3);
    }
}
}
```

This class is mainly XNA code, which is out of the scope of this book, but it can be summarized as follows:

- It creates a list of eight white vertices positioned in the eight corners.
- It creates a list of faces (composed by three indices in the vertices list).
- It creates a vertex buffer and an index buffer (the list of the points and the list of the faces).
- It creates a basicEffect to draw the cube.
- It creates a Draw method.
- It allows the user to specify a World matrix (for the object), a View matrix (for the camera), and a Projection matrix (for the projection to the screen).

> More Info You can find more information about the class XNA code at http://msdn.microsoft.com/en-us/library/bb203933(v=xnagamestudio.40).

Using this class is a fairly straightforward step in creating the application. You simply instantiate it in the Game1.LoadContent method, and then you use the new object in your Game1.Draw method:

```
Cube sabre;
protected override void LoadContent()
{
    spriteBatch = new SpriteBatch(GraphicsDevice);
    colorTexture = new Texture2D(GraphicsDevice, 640, 480, false, SurfaceFormat.Color);
    sabre = new Cube(GraphicsDevice);
}
void DrawSabre(Vector3 point, Matrix orientationMatrix)
{
    sabre.View = Matrix.Identity;
    sabre.Projection = Matrix.CreatePerspectiveFieldOfView(0.87f,
        GraphicsDevice.Viewport.AspectRatio, 0.1f, 1000.0f);
    sabre.World = Matrix.CreateScale(0.01f, 1.3f, 0.01f) * orientationMatrix * Matrix.
        CreateTranslation(point * new Vector3(1, -1, 1f));
    sabre.Draw();
}
protected override void Draw(GameTime gameTime)
{
    GraphicsDevice.Clear(Color.Black);
    GraphicsDevice.BlendState = BlendState.Opaque;
    spriteBatch.Begin();
    spriteBatch.Draw(colorTexture, new Rectangle(0, 0, GraphicsDevice.Viewport.Width,
    GraphicsDevice.Viewport.Height), Color.White);
    spriteBatch.End();

    DrawSabre(new Vector3(0, 0, 0.5f), Matrix.Identity);

    // Base
    base.Draw(gameTime);
}
```

The main part of this code to note here is the DrawSabre method, which stretches the Cube object with a scale matrix. It also takes a position and a rotation as parameters. You will use these parameters later to synchronize the position and the orientation of the saber with the position and the orientation of your hand.

Figure 11-5 shows the image that results when you add the basic saber object.

![](img/d36cd0f5d8cda00458dcd32b68eceec3_208_0.png)

FIGURE 11-5 The first display of the lightsaber: a stretched cube positioned at the center of the screen.

## Controlling the saber

To control the position and the orientation of the lightsaber, you use the Kinect skeleton stream to look for the position of the hand that will hold the saber. To make this application even more fun, you can support up to two players by handling two tracked skeletons—that is, you can effectively create a lightsaber duel.

So, the main job of the following code (which you need to add in the Game1 class) is to detect and store the position and orientations of the saber-holding hand of each player:

```
using System.Linq;
Skeleton[] skeletons;

Vector3 p1LeftHandPosition { get; set; }
Matrix p1LeftHandMatrix { get; set; }
bool p1IsActive { get; set; }

Vector3 p2LeftHandPosition { get; set; }
Matrix p2LeftHandMatrix { get; set; }
bool p2IsActive { get; set; }

void GetSkeletonFrame()
{
    if (kinectSensor == null)
        return;

    SkeletonFrame frame = kinectSensor.SkeletonStream.OpenNextFrame(0);

    if (frame == null)
        return;

    if (skeletons == null)
    {
        skeletons = new Skeleton[frame.SkeletonArrayLength];
    }
    frame.CopySkeletonDataTo(skeletons);

    bool player1 = true;

    foreach (Skeleton data in skeletons)
    {
        if (data.TrackingState == SkeletonTrackingState.Tracked)
        {
            foreach (Joint joint in data.Joints)
            {
                // Quality check
                if (joint.TrackingState != JointTrackingState.Tracked)
                    continue;

                switch (joint.JointType)
                {
                    case JointType.HandLeft:
                    {
                        if (player1)
                        {
                            p1LeftHandPosition = joint.Position.ToVector3();
                            p1LeftHandMatrix = data.BoneOrientations.Where(
                            b => b.EndJoint == JointType.HandLeft)
                            .Select(b => b.AbsoluteRotation).FirstOrDefault().Matrix.ToMatrix();
                        }
                        else
                        {
                            p2LeftHandPosition = joint.Position.ToVector3();
                            p2LeftHandMatrix = data.BoneOrientations.Where(
                            b => b.EndJoint == JointType.HandLeft)
                            .Select(b => b.AbsoluteRotation).FirstOrDefault().Matrix.ToMatrix();
                            break;
                        }
                    }
                }
            }
        }

        if (player1)
        {
            player1 = false;
            p1IsActive = true;
        }
        else
        {
            p2IsActive = true;
            return;
        }
    }

    if (player1)
        p1IsActive = false;
    p2IsActive = false;
}
```

To convert from Kinect space to XNA 3D space, this code uses some extension methods, defined as follows:

```
using Microsoft.Kinect;
using Microsoft.Xna.Framework;

namespace KinectSabre
{
    public static class Tools
    {
        public static Vector3 ToVector3(this SkeletonPoint vector)
        {
            return new Vector3(vector.X, vector.Y, vector.Z);
        }

        public static Matrix ToMatrix(this Matrix4 value)
        {
            return new Matrix(
                value.M11, value.M12, value.M13, value.M14,
                value.M21, value.M22, value.M23, value.M24,
                value.M31, value.M32, value.M33, value.M34,
                value.M41, value.M42, value.M43, value.M44);
        }
    }
}
```

Note that the orientation matrix and the position vector are already expressed in the real-world coordinates (relative to the sensor), so you do not need to provide code to compute the saber's position and orientation (a direct mapping takes care of this).
