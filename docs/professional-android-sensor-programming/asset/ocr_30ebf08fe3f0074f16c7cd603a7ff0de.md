# LISTING 12-5: Creating the SurfaceView

```
public class Preview extends ViewGroup implements SurfaceHolder.Callback {
    private SurfaceHolder mHolder;
    private SurfaceView mSurfaceView;

    public Preview(Context context, AttributeSet attributeSet) {
        super(context, attributeSet);
        mSurfaceView = new SurfaceView(context, attributeSet);
        addView(mSurfaceView);
        // Install a SurfaceHolder.Callback so we get notified when the
        // underlying surface is created and destroyed.
        mHolder = mSurfaceView.getHolder();
        mHolder.addCallback(this);
        mHolder.setType(SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS);
    }
}
```

The other thing you'll notice about Preview's constructor is that it creates a SurfaceHolder (mHolder) to manage the SurfaceView. mHolder is the object that is used to communicate with the camera (through a callback in Preview) and connect it to the SurfaceView. Note that mHolder's type is set to SurfaceHolder.SURFACE_TYPE_PUSH_BUFFERS. In some releases of Android, this was required for a SurfaceView used to show a camera preview (in later releases it is ignored).

Look next at the surfaceCreated() and surfaceDestroyed() methods in Preview, shown in Listing 12-6. These are the callback methods the SurfaceHolder uses to communicate with the Preview class. You told the SurfaceHolder about them when you invoked mHolder's addCallback() method in Listing 12-5. The camera can't start using the SurfaceView until it has been created, which doesn't happen immediately. So the surfaceCreated() callback connects the camera to the SurfaceView through its SurfaceHolder, and surfaceDestroyed() terminates any camera preview that is going on.

# LISTING 12-6: SurfaceHolder callback methods

```
public void surfaceCreated(SurfaceHolder holder) {
    try {
        if (mCamera == null) {
            mCamera.setPreviewDisplay(holder);
        }
    } catch (IOException exception) {
        Log.e(TAG, "*IOException caused by setPreviewDisplay()", exception);
    }
}
```

```
public void surfaceDestroyed(SurfaceHolder holder) {
    if (mCamera == null) {
        mCamera.stopPreview();
    }
}
```