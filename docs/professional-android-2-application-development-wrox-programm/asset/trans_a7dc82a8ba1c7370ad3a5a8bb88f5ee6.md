

private int measure(int measureSpec) {
    int result = 0;

    // Decode the measurement specifications.
    int specMode = MeasureSpec.getMode(measureSpec);
    int specSize = MeasureSpec.getSize(measureSpec);

    if (specMode == MeasureSpec.UNSPECIFIED) {
        // Return a default size of 200 if no bounds are specified.
        result = 200;
    } else {
        // As you want to fill the available space
        // always return the full available bounds.
        result = specSize;
    }

    return result;
}

- 3. 创建两个新的资源文件，用于存储绘制指南针所需的颜色和文本字符串。

- 3.1. 创建文本字符串资源 res/values/strings.xml。

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Compass</string>
    <string name="cardinal_north">N</string>
    <string name="cardinal_east">E</string>
    <string name="cardinal_south">S</string>
    <string name="cardinal_west">W</string>
</resources>
```

- 3.2. 创建颜色资源 res/values/colors.xml。

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="background_color">#FF5555</color>
    <color name="marker_color">#AFFFFFF</color>
    <color name="text_color">#AFFFFFF</color>
</resources>
```

- 4. 现在返回到 CompassView 类。添加一个新属性来存储显示的方位角，并为其创建 get 和 set 方法。

```
private float bearing;

public void setBearing(float _bearing) {
    bearing = _bearing;
}
public float getBearing() {
    return bearing;
}
```

- 5. 接下来，返回到 initCompassView 方法，获取步骤 3 中创建的每个资源的引用。将字符串值存储为实例变量，并使用颜色值创建新的类作用域 Paint 对象。你将在下一步使用这些对象来绘制指南针表盘。

```
private Paint markerPaint;
private Paint textPaint;
private Paint circlePaint;
private String northString;
private String eastString;
private String southString;
private String westString;
private int textHeight;

protected void initCompassView() {
    setFocusable(true);

    circlePaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    circlePaint.setColor(r.getColor(R.color.background_color));
    circlePaint.setStyle(Paint.Style.FILL_AND_STROKE);

    Resources r = this.getResources();
    northString = r.getString(R.string.cardinal_north);
    eastString = r.getString(R.string.cardinal_east);
    southString = r.getString(R.string.cardinal_south);
    westString = r.getString(R.string.cardinal_west);

    textPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    textPaint.setColor(r.getColor(R.color.text_color));

    textHeight = (int)textPaint.measureText("YY");

    markerPaint = new Paint(Paint.ANTI_ALIAS_FLAG);
    markerPaint.setColor(r.getColor(R.color.marker_color));
}
```

- 6. 最后一步是使用你在步骤 5 中创建的 String 和 Paint 对象来绘制指南针表盘。以下代码片段仅附有有限的注释。你可以在第 15 章中找到关于在 Canvas 上绘制和使用高级 Paint 效果的更多细节。

- 6.1. 首先在 CompassView 类中重写 onDraw 方法。
- @Override
- protected void onDraw(Canvas canvas) {

- 6.2. 找到控件的中心，并将最短边的长度存储为指南针的半径。
- int px = getMeasuredWidth() / 2;
- int py = getMeasuredHeight() / 2;
- int radius = Math.min(px, py);

- 6.3. 绘制外边界，并使用 drawCircle 方法为指南针表盘着色背景。使用你在步骤 5 中创建的 circlePaint 对象。
- // Draw the background
- canvas.drawCircle(px, py, radius, circlePaint);

- 6.4. 这个指南针通过旋转表盘来显示当前方向，使得当前方向始终位于设备顶部。为实现此目的，请以当前方向的相反方向旋转画布。

```
// Rotate our perspective so that the 'top' is
// facing the current bearing.
canvas.save();
canvas.rotate(-bearing, px, py);
```

- 6.5. 剩下的就是绘制刻度了。旋转画布一整圈，每 15 度绘制一个刻度，每 45 度绘制一个缩写的方向字符串。

```
int textWidth = (int)textPaint.measureText("W");
int cardinalX = px-textWidth/2;
int cardinalY = py-radius+textHeight;

// Draw the marker every 15 degrees and text every 45.
// Draw a marker.
for (int i = 0; i < 24; i++) {
    // Draw a marker.
    canvas.drawLine(px, py-radius, px, py-radius+10, markerPaint);
    canvas.save();
    canvas.translate(0, textHeight);

    // Draw the cardinal points
    if (i % 6 == 0) {
        String dirString = "";
        switch (i) {
        case(0) : {
            dirString = northString;
            int arrowY = 2*textHeight;
            canvas.drawLine(px, arrowY, px-5, 3*textHeight, markerPaint);
            canvas.drawLine(px, arrowY, px+5, 3*textHeight, markerPaint);
            break;
        }
        case(6) : dirString = eastString; break;
        case(12) : dirString = southString; break;
        case(18) : dirString = westString; break;
        }
        canvas.drawText(dirString, cardinalX, cardinalY, textPaint);
    }
    else if (i % 3 == 0) {
        // Draw the text every alternate 45deg
        String angleString = String.valueOf(i*15);
        float angleTextWidth = textPaint.measureText(angle);
        int angleTextX = (int) (px-angleTextWidth/2);
        int angleTextY = py-radius+textHeight;
        canvas.drawText(angle, angleTextX, angleTextY, textPaint);
    }
    canvas.restore();
    canvas.rotate(15, px, py);
}
canvas.restore();
```

- 7. 要查看指南针，请修改 main.xml 布局资源，并用你的新 CompassView 替换 TextView 引用。此过程将在下一节中详细说明。

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:orientation="vertical"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    >
    <com.paad.compass.CompassView
        android:id="@+id/compassView"
        android:layout_width="fill_parent"
        android:layout_height="fill_parent"
        />
</LinearLayout>
```

- 8. 运行 Activity，你应该能看到显示的 CompassView。请参阅第 14 章，了解如何将 CompassView 绑定到设备的指南针。

本示例中的所有代码片段均属于第 4 章 Compass 项目，可在 Wrox.com 下载。

## 使用自定义控件

创建自己的自定义 View 后，你可以像使用任何其他 View 一样在代码和布局中使用它们。清单 4-15 展示了如何重写 onCreate 方法，以将前一示例中创建的 CompassView 添加到 Activity 中。

### 清单 4-15：使用自定义 View

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    CompassView cv = new CompassView(this);
    setContentView(cv);
    cv.setBearing(43);
}
```

要在布局资源中使用相同的控件，请在布局定义中创建新节点时指定完全限定的类名，如以下 XML 片段所示。

```
<com.paad.compass.CompassView
    android:id="@+id/compassView"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    />
```

你可以像往常一样使用以下代码来扩充布局并获取 CompassView 的引用：

```
@Override
public void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.main);
    CompassView cv = (CompassView)this.findViewById(R.id.compassView);
    cv.setBearing(43);
}
```

## 可绘制资源

在第 3 章中，你了解了资源框架，并学习了如何外部化应用程序资源以及为不同硬件平台包含替代资产。

在本节中，你将了解几种新的 Drawable 资源类型——包括形状、变换和复合 Drawable——并学习如何使用这些资源来创建与屏幕尺寸和分辨率无关的用户界面。

所有这些资源都可以在代码中定义和操作，但本节将重点介绍如何使用 XML 创建这些 Drawable。

> 第 3 章中描述的资源框架可用于为不同硬件设备定义替代资源，它也适用于本节中描述的所有 XML Drawable。

### 形状、颜色和渐变

Android 包含多种可以完全在 XML 中定义的简单 Drawable 资源类型。这些包括 ColorDrawable、shapeDrawable 和 GradientDrawable 类。这些资源存储在 res/drawable 文件夹中，然后可以在代码中通过其小写 XML 文件名进行标识。

如果这些 Drawable 在 XML 中定义，并且你使用与密度无关的像素指定其属性，则运行时会平滑地缩放它们。像矢量图形一样，这些 Drawable 可以动态缩放，以便无论屏幕尺寸、分辨率或像素密度如何，都能正确显示且没有缩放伪影。此规则的显著例外是渐变 Drawable，它们需要以像素定义的渐变半径。

如你在本章后面将看到的，你可以将这些 Drawable 与变换 Drawable 和复合 Drawable 结合使用。它们共同可以产生动态、可缩放的 UI 元素，这些元素需要更少的资源，并且在任何屏幕上都会显示清晰。

### 颜色 Drawable

ColorDrawable 是 XML 定义的 Drawable 中最简单的一种，它允许你基于单一纯色指定图像资产。颜色 Drawable 定义为 Drawable 资源文件夹中使用 `<color>` 标签的 XML 文件。清单 4-16 显示了纯红色 Color Drawable 的 XML。

### 清单 4-16：纯红色 Drawable 资源

```
<?xml version="1.0" encoding="utf-8"?>
<color xmlns:android="http://schemas.android.com/apk/res/android"
    android:color="#FF0000" />
```

### 形状 Drawable

形状 Drawable 资源允许你通过使用 `<shape>` 标签定义尺寸、背景和描边/轮廓来定义简单的原始形状。

