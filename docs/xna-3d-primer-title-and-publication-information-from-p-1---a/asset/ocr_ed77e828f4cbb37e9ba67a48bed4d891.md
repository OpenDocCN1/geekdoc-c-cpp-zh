Since you need to rotate b, the turret, around the Z-axis, you can use the sign of the cross-product with the dot product of our player c to get the final angle:

```
Math.Acos(Vector3.Dot(Vector3.Normalize(b), Vector3.Normalize(c)))
* Math.Sign(Vector3.Cross(b, c).Z)
-0.7853981805117917
```

# Working with Quaternions

I'm almost done with the math, but there is one more concept to cover before I can move on. In the prior examples I kept the Z-axis at zero, but what about rotations along an arbitrary axis? Then you need a quaternion!

A quaternion is a rotation around a vector. You can create a quaternion explicitly with the Quaternion class or implicitly with methods like Matrix.CreateFromAxisAngle. Quaternions are sometimes represented as four-dimensional (4D) vectors that have components X, Y, Z, and W, but these values would not hold what you might expect. Consider the following two vectors:

```
Vector3 a = new Vector3(2f, 2f, 3f);
Vector3 b = new Vector3(2f, 2f, -3f);
```

I've given these vectors the same length so that it will be easy to see the quaternion in action. Using what you've learned in the section on vectors, you can calculate the cross-product and rotation angle:

```
Vector3.Cross(a, b)
(X:-12 Y:12 Z:0)
Math.Acos(Vector3.Dot(Vector3.Normalize(a), Vector3.Normalize(b)))
1.6296538180344839
```

Looking at the cross-product, it's not obvious what sign you should multiply the dot product by. Even if I figured that part out, I can't rotate this vector along the X-, Y-, or Z-axis alone — I would need to figure out a combination of all three axes. What I really want to do is rotate the vector around the cross-product, and I can do that by creating a quaternion:

```
Quaternion q = Quaternion.CreateFromAxisAngle(
Vector3.Normalize(Vector3.Cross(a, b)),
(float)Math.Acos(Vector3.Dot(Vector3.Normalize(a), Vector3.Normalize(b))));
```

Notice that I normalized the cross-product. Before I didn't care about the value, only the sign, but now the value will play a role in the rotation. Before I apply the rotation, take a look at the X, Y, Z, and W values of q:

```
q
{X:-0.5144958 Y:0.5144958 Z:0 W:0.6859943}
```

You might have expected w to match the value of the rotation, but it's not close. It also doesn't match the value of the dot product, which is -0.0588, and even more interesting, x, y, and z don't match the normalized cross-product vector, which is -0.71, 0.71, 0.0. Had I created the quaternion with the Vector3, float constructor, these values would match up: