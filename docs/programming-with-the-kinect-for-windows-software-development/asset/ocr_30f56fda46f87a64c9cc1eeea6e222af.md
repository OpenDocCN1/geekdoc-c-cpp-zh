```
b => b.EndJoint == JointType.HandleLeft)
.Select(b => b.AbsoluteRotation).FirstOrDefault().Matrix.ToMatrix();
break;
} }
```

```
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
} }
```

```
if (player1)
p1IsActive = false;
}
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