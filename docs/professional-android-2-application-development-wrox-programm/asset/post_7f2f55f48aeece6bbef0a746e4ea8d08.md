
### LISTING 15-23: Surface View skeleton implementation

```
import android.content.Context;
import android.graphics.Canvas;
import android.view.SurfaceHolder;
import android.view.SurfaceView;

public class MySurfaceView extends SurfaceView implements
    SurfaceHolder.Callback {

    private SurfaceHolder holder;
    private MySurfaceViewThread mySurfaceViewThread;
    private boolean hasSurface;

    MySurfaceView(Context context) {
        super(context);
        init();
    }

    private void init() {
        // Create a new SurfaceHolder and assign this class as its callback.
        holder = getHolder();
        holder.addCallback(this);
        hasSurface = false;
    }

    public void resume() {
        // Create and start the graphics update thread.
        if (mySurfaceViewThread == null) {
            mySurfaceViewThread = new MySurfaceViewThread();
        }

        if (hasSurface == true) {
            mySurfaceViewThread.start();
        }
    }

    public void pause() {
        // Kill the graphics update thread
        if (mySurfaceViewThread != null) {
            mySurfaceViewThread.requestExitAndWait();
            mySurfaceViewThread = null;
        }
    }

    public void surfaceCreated(SurfaceHolder holder) {
        hasSurface = true;
        if (mySurfaceViewThread == null) {
            mySurfaceViewThread.start();
        }
    }

    public void surfaceDestroyed(SurfaceHolder holder) {
        hasSurface = false;
        pause();
    }

    public void surfaceChanged(SurfaceHolder holder, int format,
             int w, int h) {
        if (mySurfaceViewThread == null) {
            mySurfaceViewThread.onWindowResize(w, h);
        }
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

## Creating 3D Controls with a Surface View

Android includes full support for the OpenGL ES 3D rendering framework including support for hardware acceleration on devices that offer it. The SurfaceView provides a Surface onto which you can render your OpenGL scenes.

OpenGL is commonly used in desktop applications to provide dynamic 3D interfaces and animations. Resource-constrained devices don't have the capacity for polygon handling that's available on desktop PCs and gaming devices that feature dedicated 3D graphics processors. Within your applications, consider the load your 3D Surface View will be placing on your processor, and attempt to keep the total number of polygons being displayed, and the rate at which they're updated, as low as possible.

Creating a Doom clone for Android is well out of the scope of this book, so I'll leave it to you to test the limits of what's possible in a mobile 3D user interface. Check out the GLSurfaceView API demo example included in the SDK distribution to see an example of the OpenGL ES framework in action.

## Creating Interactive Controls

Anyone who's used a mobile phone will be painfully aware of the challenges associated with designing intuitive user interfaces for mobile devices. Touch screens have been available on mobiles for many years, but it's only recently that touch-enabled interfaces have designed to be used by fingers rather than styluses.

Full physical keyboards have also become common, with the compact size of the slide-out or flip-out keyboard introducing its own challenges.

As an open framework, Android is expected to be available on a wide variety of devices featuring many different permutations of input technologies including touch screens, D-pads, trackballs, and keyboards.

The challenge for you as a developer is to create intuitive user interfaces that make the most of whatever input hardware is available, while introducing as few hardware dependencies as possible.

The techniques described in this section show how to listen for (and react to) user input from key presses, trackball events, and touch-screen taps using the following event handlers in Views and Activities:

- `onKeyDown` Called when any hardware key is pressed
- `onKeyUp` Called when any hardware key is released
- `onTrackballEvent` Triggered by movement on the trackball
- `onTouchEvent` The touch-screen event handler, triggered when the touch screen is touched, released, or dragged

## Using the Touch Screen

Mobile touch screens have existed since the days of the Apple Newton and the Palm Pilot, although their usability has had mixed reviews. Recently this technology has enjoyed a popular resurgence, with devices like the Nintendo DS and the Apple iPhone using touch screens in innovative ways.

Modern mobiles are all about finger input — a design principle that assumes users will be using their fingers rather than a specialized stylus to touch the screen.

Finger-based touch makes interaction less precise and is often based more on movement than simple contact. Android's native applications make extensive use of finger-based touchscreen interfaces, including the use of dragging motions to scroll through lists or perform actions.

To create a View or Activity that uses touch-screen interaction, override the onTouchEvent handler.

```
@Override
public boolean onTouchEvent(MotionEvent event) {
    return super.onTouchEvent(event);
}
```

Return true if you have handled the screen press; otherwise, return false to pass events through a stack of Views and Activities until the touch has been successfully handled.

## Processing Single and Multiple Touch Events

The onTouchEvent handler is fired when the user touches the screen, once each time the position changes, and again when the contact ends. Android 2.0 (API level 5) introduced platform support for processing an arbitrary number of simultaneous touch events. Each touch event is allocated a separate pointer identifier that is referenced in the MotionEvent parameter.

> Not all touch-screen hardware reports multiple simultaneous screen presses. In cases where the hardware does not support multiple touches, the platform will return a single touch event.

Call getAction on the MotionEvent parameter to find the event type that triggered the handler. For either a single touch device, or the first touch event on a multitouch device, you can use the ACTION_UP/DOWN/MOVE/CANCEL/OUTSIDE constants to find the event type as shown in Listing 15-24.

### LISTING 15-24: Handling single (or first) touch events

```
@Override
public boolean onTouchEvent(MotionEvent event) {
    int action = event.getAction();
    switch (action) {
        case (MotionEvent.ACTION_DOWN) : // Touch screen pressed
            break;
        case (MotionEvent.ACTION_UP) : // Touch screen touch ended
            break;
        case (MotionEvent.ACTION_MOVE) : // Contact has moved across screen
            break;
        case (MotionEvent.ACTION_CANCEL) : // Touch event cancelled
            break;
        case (MotionEvent.ACTION_OUTSIDE): // Movement has occurred outside the
            // bounds of the screen element
            // being monitored
            break;
    }
    return super.onTouchEvent(event);
}
```

To track touch events from multiple pointers, you need to apply the MotionEvent.ACTION_MASK and MotionEvent.ACTION_POINTER_ID_MASK to find the touch event (either ACTION_POINTER_DOWN or
