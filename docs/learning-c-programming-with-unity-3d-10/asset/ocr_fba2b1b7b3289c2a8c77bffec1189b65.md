When we drag the Rotation Y value, we see the numbers streaming out of the Console panel. The rotations of an object are stored as a quaternion rotation value. Quaternions are special types of vectors that have four values. These values are used to both rotate and orient an object. With an xyz rotation, you're left with an ambiguous up direction. Without going too deep into quaternion mathematics and topics like the gimbal lock, we'll digress and get back to using Euler rotations, something much easier to deal with. Thankfully, Unity 3D programmers know that not everyone understands quaternions so well.

```
Debug.Log(transform.eulerAngles);
```

There's a transform.eulerAngles value that we can read instead of quaternions. From this data, we get the numbers that reflect the values, which we see in the Transform component in the Inspector panel. Putting the mouse together with the transform.eulerAngles of the camera, we're able to aim the camera. However, first, how can we effect the camera's rotation using eulerAngles?

```
transform.eulerAngles = new Vector3(30, 0, 0);
```

To test the above function, we'll make a simple statement to set the transform.eulerAngles to a new Vector3(30, 0, 0); to see if this has the desired effect.

![](bbox=[0.12, 0.385, 0.88, 0.855])

Running again tells us that yes we can aim the camera up and down using this number. We could simply map the mouseY to the eulerAngle X and see what this does.

```
transform.eulerAngles = new Vector3(mouseY, 0, 0);
```