```
new Quaternion(Vector3.Normalize(Vector3.Cross(a, b)),
Vector3.Dot(Vector3.Normalize(a), Vector3.Normalize(b)));
{X: -0.7071068 Y: 0.7071068 Z: 0 W: -0.05882351}
```

However, this would not act as expected. Quaternions are Dark Magic and are a very advanced concept that fortunately can be used by simple methods provided in the XNA Framework. To prove your quaternion q works as expected, you can use the method Vector3.Transform to apply a Matrix created from q to vector a, and it should result in being the same value as vector b:

```
Matrix rot = Matrix.CreateFromQuaternion(q);
Vector3.Transform(a, rot);
{X: 0 Y: 0 Z: -1}
```

# Controlling the Camera

The 3D camera is a never-ending source of questions on the XNA Creators Club forums. I’m going to tell you the secret to the camera that will make working with it a breeze. All that math stuff covered — ISROT, vector rotation, quaternions — applies to the camera the same way it applies to any 3D object.

# Basic Camera

It’s a good practice to isolate the camera logic into its own class, so I’ve modified the first example to use the Camera class in the following code:

```
public class Camera {
public Matrix Projection;
public Matrix View;
public Matrix World;
float distance;
float rotation;
float elevation;
public Camera() {
World = Matrix.Identity;
Projection = Matrix.CreatePerspectiveFieldOfView(
MathHelper.PiOver2, 1f, 1f, 10f);
distance = 4f;
rotation = 0f;
elevation = 0f;
}
public void Update(GameTime gameTime) {
KeyboardState keys = Keyboard.GetState();
float timeScale = (float)gameTime.ElapsedGameTime.TotalSeconds;
if (keys.IsKeyDown(Keys.Right))
```