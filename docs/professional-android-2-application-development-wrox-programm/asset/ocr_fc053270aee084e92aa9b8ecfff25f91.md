# LISTING 11-16 (continued)

```
super.onCreate(savedInstanceState);
setContentView(R.layout.main);

SurfaceView surface = (SurfaceView) findViewById(R.id.surface);
SurfaceHolder holder = surface.getHolder();
holder.addCallback(this);
holder.setType(SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS);
holder.setFixedSize(400, 300);
)

public void surfaceCreated(SurfaceHolder holder) {
if (mediaRecorder == null) {
try {
camera = camera.open();
camera.setPreviewDisplay(holder);
camera.startPreview();
... Draw on the Surface ... }
catch (IOException e) {
Log.d("CAMERA", e.getMessage());
}
}
}

public void surfaceDestroyed(SurfaceHolder holder) {
camera.stopPreview();
camera.release();
}
}
```

You’ll learn more about Surfaces in Chapter 15, although the Android SDK includes an excellent example of using a SurfaceView to display the camera preview in real time.

You can also assign a PreviewCallback to be fired for each preview frame, allowing you to manipulate or display each preview frame individually.

Call the setPreviewCallback method on the Camera object, passing in a new PreviewCallback implementation overriding the onPreviewFrame method as shown in Listing 11-17.

# LISTING 11-17: Assigning a preview frame callback

```
camera.setPreviewCallback(new PreviewCallback() {
public void onPreviewFrame(byte[] _data, Camera _camera) {
// TODO Do something with the preview image.
}
});
```

Each frame will be received by the onPreviewFrame event with the image passed through the byte array.

![](bbox=[0.035, 0.742, 0.105, 0.802])