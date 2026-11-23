

```java
Cursor c = getContentResolver().query(searchQuery, null, null, null, null);
startManagingCursor(c);

String[] from = new String[] {SearchManager.SUGGEST_COLUMN_TEXT_1};
int[] to = new int[] {android.R.id.text1};
SimpleCursorAdapter searchResults = new SimpleCursorAdapter(this,
android.R.layout.simple_list_item_1, c, from, to);
setListAdapter(searchResults);
}
}
```

- 9. 打开应用程序清单并添加新的 EarthquakeSearch Activity。确保在 DEFAULT 类别中为 SEARCH 操作添加 Intent 过滤器。你还需要添加一个 <meta-data> 标签，指定你在第 2 步中创建的可搜索 XML 资源。

```xml
<activity android:name=".EarthquakeSearch"
android:label="Earthquake Search">
<intent-filter>
<action android:name="android.intent.action.SEARCH" />
<category android:name="android.intent.category.DEFAULT" />
</intent-filter>
<meta-data
android:name="android.app.searchable"
android:resource="@xml/searchable" />
</activity>
```

- 10. 最后一步是在清单的 <application> 节点中添加一个新的 <meta-data> 标签，将 EarthquakeSearch Activity 描述为应用程序的默认搜索提供程序。

```xml
<application android:icon="@drawable/icon">
<meta-data
android:name="android.default_searchable"
android:value=".EarthquakeSearch"
/>
[ ... existing application node ... ]
</application>
```

本示例中的所有代码片段均属于第 10 章 Earthquake 项目，可在 Wrox.com 下载。

如果运行此应用程序，在任何 Activity 中按下硬件搜索键都会提供一个搜索框，在你输入时返回建议和搜索结果。要使你的结果在主屏幕快速搜索框中可用，你需要进入 设置 > 搜索 > 可搜索项目 并勾选“Earthquake”项目。

## 创建实时壁纸

实时壁纸是 Android 2.1（API 级别 7）引入的一种向主屏幕添加应用程序组件的新方式。实时壁纸让你创建动态、交互式的主屏幕背景，为你直接在主屏幕上向用户显示信息提供了一种令人兴奋的新替代方案。

实时壁纸使用 Surface 来呈现动态显示，并监听屏幕触摸事件，以便用户与显示内容进行交互。

要创建新的实时壁纸，你需要三个组件：

- 一个实时壁纸 XML 资源
- 一个壁纸服务实现
- 一个壁纸引擎实现（通过壁纸服务返回）

### 创建实时壁纸定义资源

实时壁纸资源定义是存储在 res/xml 文件夹中的 XML 文件。在 `<wallpaper>` 标签内使用属性来定义作者名称、壁纸描述以及在运行时在实时壁纸画廊中显示的缩略图。你还可以使用 `settingsActivity` 标签来指定要启动的 Activity 以配置壁纸的设置。

### 清单 10-25：示例实时壁纸资源定义

```xml
<wallpaper xmlns:android="http://schemas.android.com/apk/res/android"
    android:author="@string/author"
    android:description="@string/description"
    android:thumbnail="@drawable/wallpapericon"
/>
```

请注意，你必须为作者和描述属性值使用对现有字符串资源的引用。字符串字面量无效。

### 创建壁纸服务

扩展 `WallpaperService` 类以创建一个包装器 Service，该 Service 实例化壁纸服务引擎类。

实时壁纸的所有绘制和交互均在本章后面描述的壁纸服务引擎类中处理。重写 `onCreateEngine` 处理程序以返回自定义壁纸服务引擎的新实例，如清单 10-26 所示。

### 清单 10-26：实时壁纸服务

```java
public class MyWallpaperService extends WallpaperService {
    @Override
    public Engine onCreateEngine() {
        return new MyWallpaperServiceEngine();
    }
}
```

创建完成后，使用 `<service>` 标签将实时壁纸服务添加到应用程序清单中。实时壁纸还必须包含一个 Intent 过滤器，以监听 android.service.wallpaper.WallpaperService 操作，以及一个 <meta-data> 节点，该节点将 android.service.wallpaper 指定为 name 属性，并使用 resource 属性将其与前一节中描述的资源文件关联。

你的实时壁纸服务还必须使用 android:permission 属性要求 android.permission.BIND_WALLPAPER 权限。清单 10-27 演示了如何将清单 10-26 中的实时壁纸添加到清单。

### 清单 10-27：将实时壁纸服务添加到清单

```xml
<service android:name=".MyWallpaperService"
    android:permission="android.permission.BIND_WALLPAPER">
    <intent-filter>
        <action android:name="android.service.wallpaper.WallpaperService" />
    </intent-filter>
    <meta-data
        android:name="android.service.wallpaper"
        android:resource="@xml/wallpaper" />
</service>
```

### 创建壁纸服务引擎

WallpaperService.Engine 类是你创建实时壁纸本身的地方。

壁纸服务引擎封装了一个 Surface，用于显示壁纸并处理触摸事件。Surface 是一种专用绘制画布，支持来自后台线程的更新，因此非常适合创建平滑、动态且交互式的图形。Surface View 和触摸事件处理将在第 15 章中更详细地介绍。

要实现你自己的壁纸服务引擎，请扩展 WallpaperService.Engine 类。在开始在 Surface 上绘制之前，你必须等待它完成初始化，这由 onSurfaceCreated 事件处理程序指示。

壁纸服务引擎还包括一个 onTouchEvent 回调，用于提供与壁纸的用户交互性，以及一个 onOffsetsChanged 处理程序，用于通知你父 Activity（通常是主屏幕）已被偏移（平移）。

### 清单 10-28：壁纸服务引擎骨架代码

```java
public class MyWallpaperServiceEngine extends WallpaperService.Engine {
    @Override
    public void onCreate(SurfaceHolder surfaceHolder) {
        super.onCreate(surfaceHolder);
        // TODO Handle initialization.
    }
}

@Override
public void onOffsetsChanged(float xOffset, float yOffset,
                             float xOffsetStep, float yOffsetStep,
                             int xPixelOffset, int yPixelOffset) {
    super.onOffsetsChanged(xOffset, yOffset, xOffsetStep, yOffsetStep,
                           xPixelOffset, yPixelOffset);
    // TODO Handle homescreen offset events.
}

@Override
public void onTouchEvent(MotionEvent event) {
    super.onTouchEvent(event);
    // TODO Handle touch and motion events.
}

@Override
public void onSurfaceCreated(SurfaceHolder holder) {
    super.onSurfaceCreated(holder);
    // TODO Surface has been created, run the Thread that will
    // update the display.
}
```

## 总结

在本章中，你学习了如何为应用程序创建应用微件和实时文件夹。

特别是，你了解了如何执行以下操作：

- 实现微件并将其添加到你的应用程序中。
- 通过设置最小刷新率或使用 Intent 和 Alarm 来控制微件的更新频率。
- 使用 Remote Views 更新微件的 UI。
- 为微件添加交互性。
- 为应用程序的内容提供程序创建并注册实时文件夹。
- 向内容提供程序添加投影以提供实时文件夹架构。
- 创建并使用实时壁纸。
- 向应用程序添加搜索，并将搜索结果呈现到快速搜索框中。

在下一章中，你将探索 Android 中可用的音视频 API。你将了解使用麦克风和摄像头进行多媒体播放和录制。

