
### LISTING 15-23: Surface View 骨架实现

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

## 使用 Surface View 创建 3D 控件

Android 对 OpenGL ES 3D 渲染框架提供了完整支持，包括对提供硬件加速的设备的硬件加速支持。SurfaceView 提供了一个 Surface，你可以在其上渲染 OpenGL 场景。

OpenGL 常用于桌面应用程序，以提供动态 3D 界面和动画。资源受限的设备不具备桌面 PC 和配备专用 3D 图形处理器的游戏设备上可用的多边形处理能力。在你的应用程序中，请考虑 3D Surface View 将对处理器造成的负载，并尽量保持显示的多边形总数及其更新频率尽可能低。

为 Android 制作《毁灭战士》克隆版远超本书范围，因此我将留给你去测试移动 3D 用户界面的可能性极限。请查看 SDK 发行版中包含的 GLSurfaceView API 演示示例，以了解 OpenGL ES 框架的实际运行示例。

## 创建交互式控件

任何使用过手机的人都会深切意识到为移动设备设计直观用户界面所面临的挑战。触摸屏在手机上已存在多年，但直到最近，触控界面才开始设计为由手指而非触控笔使用。

全实体键盘也变得普遍，滑出或翻出键盘的紧凑尺寸带来了其自身的挑战。

作为开放框架，Android 预计将在各种设备上提供，这些设备具有多种不同的输入技术组合，包括触摸屏、十字键、轨迹球和键盘。

作为开发者，你的挑战是创建直观的用户界面，充分利用可用的任何输入硬件，同时尽可能少地引入硬件依赖。

本节描述的技术展示了如何在 Views 和 Activities 中使用以下事件处理程序来监听（并响应）来自按键、轨迹球事件和触摸屏点击的用户输入：

- `onKeyDown` 当任何硬件键被按下时调用
- `onKeyUp` 当任何硬件键被释放时调用
- `onTrackballEvent` 由轨迹球移动触发
- `onTouchEvent` 触摸屏事件处理程序，当触摸屏被触摸、释放或拖动时触发

## 使用触摸屏

移动触摸屏自 Apple Newton 和 Palm Pilot 时代就已存在，尽管其可用性评价不一。最近，这项技术重新流行起来，任天堂 DS 和 Apple iPhone 等设备以创新方式使用触摸屏。

现代手机的核心是手指输入——这是一种设计原则，假设用户将使用手指而非专用触控笔来触摸屏幕。

基于手指的触摸使交互不够精确，并且通常更多基于移动而非简单接触。Android 的原生应用程序广泛使用基于手指的触摸屏界面，包括使用拖动手势来滚动列表或执行操作。

要创建使用触摸屏交互的 View 或 Activity，请重写 onTouchEvent 处理程序。

```
@Override
public boolean onTouchEvent(MotionEvent event) {
    return super.onTouchEvent(event);
}
```

如果已处理屏幕按下，则返回 true；否则，返回 false 以将事件传递给 Views 和 Activities 的堆栈，直到触摸成功处理为止。

## 处理单点和多点触摸事件

当用户触摸屏幕时，onTouchEvent 处理程序会被触发，位置变化时每次触发一次，接触结束时再次触发。Android 2.0（API 级别 5）引入了对处理任意数量同时触摸事件的平台支持。每个触摸事件都分配了一个单独的指针标识符，该标识符在 MotionEvent 参数中引用。

> 并非所有触摸屏硬件都会报告多个同时的屏幕按下。在硬件不支持多点触摸的情况下，平台将返回单个触摸事件。

在 MotionEvent 参数上调用 getAction 以查找触发处理程序的事件类型。对于单点触摸设备，或多点触摸设备上的第一个触摸事件，你可以使用 ACTION_UP/DOWN/MOVE/CANCEL/OUTSIDE 常量来查找事件类型，如 LISTING 15-24 所示。

### LISTING 15-24: 处理单点（或第一个）触摸事件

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

要跟踪来自多个指针的触摸事件，你需要应用 MotionEvent.ACTION_MASK 和 MotionEvent.ACTION_POINTER_ID_MASK 来查找触摸事件（要么是 ACTION_POINTER_DOWN 或
