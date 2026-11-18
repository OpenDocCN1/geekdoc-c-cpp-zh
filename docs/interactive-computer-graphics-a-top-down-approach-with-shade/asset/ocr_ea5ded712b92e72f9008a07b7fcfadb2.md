where it will be converted to camera coordinates. The viewing transformation will assume that vertex data it starts with is in camera coordinates.

An equivalent view is that the camera is still at the origin in its own frame, and the model-view matrix is applied to primitives specified in this system. In practice, you can use either view. But be sure to take great care regarding where in your program the primitives are specified relative to changes in the model-view matrix.

At any given time, the model-view matrix encapsulates the relationship between the camera frame and the object frame. Although combining the modeling and viewing transformations into a single matrix may initially cause confusion, on closer examination this approach is a good one. If we regard the camera as an object with geometric properties, then transformations that alter the position and orientation of objects should also affect the position and orientation of the camera relative to these objects.

The next problem is how we specify the desired position of the camera and then implement camera positioning in OpenGL. We outline three approaches, one in this section and two in Section 4.3.2. Two others are given as exercises (Exercises 4.2 and 4.3).

Our first approach is to specify the position indirectly by applying a sequence of rotations and translations to the model-view matrix. This approach is a direct application of the instance transformation that we presented in Chapter 3, but we must be careful for two reasons. First, we usually want to specify the camera’s position and orientation *before* we position any objects in the scene. Second, the order of transformations on the camera may appear to be backward from what you might expect.

Consider an object centered at the origin. The camera is in its initial position, also at the origin, pointing down the negative z-axis. Suppose that we want an image of the faces of the object that point in the positive z-direction. We must move the camera *away* from the origin. If we allow the camera to remain pointing in the negative z-direction, then we want to move the camera backward along the positive z-axis, and the proper transformation is

```
T = [ 1 0 0 0 ]
    [ 0 1 0 0 ]
    [ 0 0 1 -d ]
    [ 0 0 0 1 ] ,
```

where d is a positive number.

Many people find it helpful to interpret this operation as moving the camera frame relative to the object frame. This point of view has a basis in classical viewing. In computer graphics, we usually think of objects as being positioned in a fixed frame,