Let's check how our Update() function is handled. The first part also handles the camera zoom factor:

```
bool TopDownCamera::Update(float ElapsedSeconds) {
    if (!IsActive) return false;

    // Zoom control with mouse wheel
    cameraZoom -= GetMouseWheelMove() * zoomSpeed;
    if (cameraZoom < 5.0f) cameraZoom = 5.0f;
    if (cameraZoom > 25.0f) cameraZoom = 25.0f;
}
```

The second part is to calculate the camera position and rotation:

```
//Calculate the camera's position
_Camera.position.x = _Camera.target.x -
    sin(mCameraHorizontalAngleShift) * cameraZoom;
_Camera.position.z = _Camera.target.z -
    cos(mCameraHorizontalAngleShift) * cameraZoom;
_Camera.position.y = cameraZoom + mCameraVerticalOffset ;
```

The last part handles the keyboard and mouse input of the camera movement and rotation:

```
// Pan camera with arrow keys
if (IsKeyDown(KEY_UP)) _Camera.target.z -= cameraPanSpeed;
if (IsKeyDown(KEY_DOWN)) _Camera.target.z += cameraPanSpeed;
if (IsKeyDown(KEY_LEFT)) _Camera.target.x -= cameraPanSpeed;
if (IsKeyDown(KEY_RIGHT)) _Camera.target.x += cameraPanSpeed;

// Rotate the camera around the player when right mouse button is held
if (IsMouseButtonDown(MOUSE_BUTTON_RIGHT)) {
    mCameraHorizontalAngleShift += GetMouseDelta().x * 0.01f;
    mCameraVerticalOffset += GetMouseDelta().y * 0.01f;
}

return true;
}
```

Games using a top-down camera often need to allow players to select SceneActor objects visible within the camera's view. To achieve this, we implement object picking in the Update() function of the main application class, Demo5RTSCam.