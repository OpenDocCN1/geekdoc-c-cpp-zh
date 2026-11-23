

相机方向需要更多解释。数码相机使用图像传感器，它捕获图像并将其作为像素数组提供，你可以将坐标 (0, 0) 视为左上角，如图 12-1 所示。但是，(0, 0) 处的像素可能来自图像传感器的任何角落，具体取决于相机设计——图 12-1 显示了一个图像传感器，其中 (0, 0) 处的像素来自传感器的右上角。因此，你需要知道像素数组必须旋转多少度，才能再次与图像传感器对齐。这就是相机方向。

你可能会认为图 12-1 中的相机方向是 90°，但这实际上取决于相机位于 Android 设备的前面还是后面。如果相机在设备背面，则围绕相机轴顺时针旋转图像 90° 是正确的。但如果相机在设备正面，相机轴指向相反方向，因此 90° 顺时针旋转会导致图像倒置显示。你实际上需要进行 90° 逆时针旋转，这与顺时针旋转 270° 是同一件事。

![](img/9b4c517d7ae4205d22fc5e6e5be9c78a_297_0.png)

这些计算在 setCameraDisplayOrientation() 中完成，来自 ManagedCamera Activity（这是 http://developer.android.com/reference/android/hardware/Camera.html#setDisplayOrientation(int) 的简化版本，如清单 12-8 所示。（LiveCapturePlus 和本章中的其他示例通过从中派生自己的活动来使用此 Activity。）你首先将当前显示方向从枚举值转换为数值。现在，可以将显示方向视为完成部分工作，以使相机图像正确定向——毕竟，用户已经为你旋转了显示屏（和图像）。你需要计算还需要什么额外旋转。对于后置相机，你只需计算你想要的旋转（即相机方向）与显示方向之间的差值即可。前置相机的计算相同，但你先按相机方向进行逆时针旋转（即 360 减去相机方向）。然后你调用 setDisplayOrientation() 将计算出的旋转应用到相机图像。

### 清单 12-8：setCameraDisplayOrientation

```
public void setCameraDisplayOrientation() {
    CameraInfo cameraInfo = new CameraInfo();
    Camera.getCameraInfo(mCameraCurrentlyLocked, cameraInfo);
    int rotation = getWindowManager().getDefaultDisplay()
    .getRotation();
    int degrees = 0;
    switch (rotation) {
    case Surface.ROTATION_0: degrees = 0; break;
    case Surface.ROTATION_90: degrees = 90; break;
    case Surface.ROTATION_180: degrees = 180; break;
    case Surface.ROTATION_270: degrees = 270; break;
    }

    int desiredRotation =
    (cameraInfo.facing == Camera.CameraInfo.CAMERA_FACING_FRONT) ?
    (360 - cameraInfo.orientation) : cameraInfo.orientation;
    int result = (desiredRotation - degrees + 360) % 360;
    mCamera.setDisplayOrientation(result);
}
```

## 缩放

LiveCapturePlus 通过在 switchCamera() 中进行简单测试来确定是否应启用相机缩放按钮：

```
mButtonZoom.setEnabled(cameraParameters.isZoomSupported()
&& cameraParameters.getMaxZoom() > 0);
```

getMaxZoom() 返回的值可能会因预览大小而异，这就是为什么 LiveCapturePlus 在确定如何显示预览以及预览大小之后（在 setCameraDisplayOrientation() 中）调用它。

> 你绝不应该在先调用 isZoomSupported() 确保其被允许之前调用 getMaxZoom()。某些相机在使用特定相机预览大小根本不支持缩放，因此在设置预览大小后，始终要测试 isZoomSupported()。另外，某些相机对 getMaxZoom() 返回 0 以指示不支持缩放，而不是对 isZoomSupported() 返回 false。

在此示例中，缩放的实际控制是在缩放按钮的 OnClickListener 中完成的：

```
Camera.Parameters cameraParameters = mCamera.getParameters();
cameraParameters.setZoom(cameraParameters.getZoom() + 1)
% cameraParameters.getMaxZoom() + 1);
mCamera.setParameters(cameraParameters);
```

这里发生的一切就是：每次用户按下缩放按钮时，你都会将缩放推进到下一级。缩放值是一个任意整数值。缩放的实际放大比率可在 getZoomRatios() 中获得。

## 对焦

对焦定义为物体成像尽可能清晰的距离。在 Android 设备中，对焦由一个字符串控制，这使得可以描述许多不同的对焦设置选项。你可以将其设置为无穷远、固定值，或用于微距镜头的近距离拍摄（你将在本章后面了解如何使用自动对焦）。

首先，说说微距镜头的重要性。在 Android 上进行图像处理时，你通常需要查看靠近相机的物体——条形码、文本等等。使用普通镜头做这几乎是不可能的，因为当你将相机移近物体时，它就会失去对焦。你要么将相机移得足够远以使物体对焦（但此时图像很小），要么将其移近以获得足够大的图像（但此时它又失去了对焦）。这就是为什么 Android 设备通常配备微距镜头非常棒的原因，微距镜头设计用于在近距离对焦良好，并提供良好的放大效果。

使用对焦的过程与缩放类似。当你切换到新相机时，如果存在任何支持的对焦模式，则启用对焦：

```
mFocusModes = cameraParameters.getSupportedFocusModes();
mButtonFocus.setEnabled(mFocusModes.size() > 0);
```

然后你在 mButtonFocus 的 onClick() 处理程序中遍历相机支持的各种对焦模式：

```
Camera.Parameters cameraParameters = mCamera.getParameters();
mFocusMode = (mFocusMode + 1) % mFocusModes.size();
cameraParameters.setFocusMode(mFocusModes.get(mFocusMode));
mCamera.setParameters(cameraParameters);
```

## 切换相机

mButtonSwitch 的 onClick() 代码使用 Preview 类中的 switchCamera() 方法在一个相机和下一个相机之间切换。它还管理其内部状态（哪些按钮已启用等等）。这里重要的是：在切换相机之前停止相机预览，并在打开下一个相机之前释放前一个相机。

只有在设置相机预览大小和显示方向后，才应重新启动相机预览。onClick() 调用 MainCameraActivity 中的 advanceCamera() 方法来执行此操作：

```
protected void advanceCamera()
{
    mCamera.stopPreview();
    mCamera.release();
    mDefaultCameraId = (mDefaultCameraId + 1) % mNumberOfCameras;
    mCamera = Camera.open(mDefaultCameraId);
    setCameraDisplayOrientation();
}
```

## 闪光灯

Android 相机上可能可用的闪光灯模式如表 12-1 所示。闪光灯通常在实时捕获中不可用，因此 LiveCapturePlus 中控制它的代码通常没有任何效果，但控制闪光灯的过程已得到说明。

## 设置相机参数时的 RuntimeExceptions

闪光灯的一个特性——以及其他一些相机参数，例如白平衡——是：即使你使用的是“合法”模式，设置它们也可能生成 RuntimeException。这显然是因为相机处于与请求参数不一致的状态。这种 RuntimeException 的使用似乎大多未被记录。是否生成 RuntimeException 的决定可能取决于相机制造商。这就是在 onClick 监听器中捕获（并忽略）RuntimeException 的原因。该应用程序也可以向用户报告设置相机参数失败，或记录该相机不支持请求的参数，并在将来避免使用它。

### 表 12-1：Android 闪光灯模式

| FLASH MODE | DESCRIPTION |
|---|---|
| FLASH_MODE_AUTO | 如果需要，则使用闪光灯 |
| FLASH_MODE_OFF | 闪光灯永远不会被使用 |
| FLASH_MODE_ON | 拍摄快照时将触发闪光灯 |
| FLASH_MODE_RED_EYE | 如果需要，闪光灯将在捕获前预先触发以减少红眼，然后在拍摄快照时触发 |
| FLASH_MODE_TORCH | 闪光灯持续开启 |

## 其他相机参数

相机支持许多其他可控参数，这些参数也在 LiveCapturePlus 中进行控制。

## 白平衡

环境光对捕获图像颜色的影响非常显著——如果没有白平衡补偿，在白炽灯照明下的室内场景看起来会发橙色——补偿这一点的一种方法是使用相机的白平衡功能。

Camera.Parameters 类中支持的白平衡设置如下列表所示。LiveCapturePlus 以与对焦、闪光灯和缩放相同的方式控制白平衡。

- WHITE_BALANCE_AUTO
- WHITE_BALANCE_CLOUDY_DAYLIGHT
- WHITE_BALANCE_DAYLIGHT
- WHITE_BALANCE_FLUORESCENT
- WHITE_BALANCE_INCANDESCENT

