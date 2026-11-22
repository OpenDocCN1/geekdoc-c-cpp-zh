Most of the setup code is the same as usual. However, when we assign CameraMode as CAMERA_FIRST_PERSON and add it to the scene, Knight will activate first-person mode and enable input control for first-person mode.

The first-person mode will enable the control to move the camera in the scene. You can use WASD to move the camera position or use the arrow key/mouse to make the camera look around.

Knight automatically calls raylib's UpdateCamera() API in the base class of PerspectiveCamera. There is no need to call UpdateCamera() in your Knight application as long as you create and add a PerspectiveCamera object in the _Scene object.

# Using the orthogonal camera

The Demo50rtho demo project demonstrates the use of the built-in orthogonal camera of Knight to display a scene:

```
OrthogonalCamera* OrthCam = NULL;
OrthCam = _Scene->CreateSceneObject<OrthogonalCamera>("Orthogonal Camera");
OrthCam->SetUp(Vector3{ 0.0f, 15.0f, 15.0f }, Vector3{ 0.0f, 0.0f, 0.0f },
20.0f);
```

This time, we use the built-in OrthogonalCamera class instead of the PerspectiveCamera class to create the orthogonal camera.

The Setup() function allows you to specify the initial position of the camera, the target position it looks at, and a zoom factor.

The orthogonal camera enables mouse wheel input to adjust the zoom factor of the camera, as well as mouse moves to change the viewing angle while holding down the right mouse button. If you try to play around with the viewing angle, you will find the object in the scene will not distort like the perspective camera does.