```
public void surfaceChanged(SurfaceHolder holder, int format,
             int w, int h) {
    if (mySurfaceViewThread == null) {
        mySurfaceViewThread.onWindowResize(w, h);
    }
}

class MySurfaceViewThread extends Thread {
    private boolean done;

    MySurfaceViewThread() {
        super();
        done = false;
    }

    @Override
    public void run() {
        SurfaceHolder surfaceHolder = holder;

        // Repeat the drawing loop until the thread is stopped.
        while (!done) {
            // Lock the surface and return the canvas to draw onto.
            Canvas canvas = surfaceHolder.lockCanvas();
            // TODO: Draw on the canvas!
            // Unlock the canvas and render the current image.
            surfaceHolder.unlockCanvasAndPost(canvas);
        }
    }

    public void requestExitAndWait() {
        // Mark this thread as complete and combine into
        // the main application thread.
        done = true;
        try {
            join();
        } catch (InterruptedException ex) {
        }
    }

    public void onWindowResize(int w, int h) {
        // Deal with a change in the available surface size.
    }
}
```

# Creating 3D Controls with a Surface View

Android includes full support for the OpenGL ES 3D rendering framework including support for hardware acceleration on devices that offer it. The SurfaceView provides a Surface onto which you can render your OpenGL scenes.

OpenGL is commonly used in desktop applications to provide dynamic 3D interfaces and animations. Resource-constrained devices don't have the capacity for polygon handling that's available on desktop PCs and gaming devices that feature dedicated 3D graphics processors. Within your applications,