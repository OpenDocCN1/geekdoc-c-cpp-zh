

有关 Android 清单文件中 `<uses-configuration>` 标记的更多信息，请参阅 Android SDK 参考文档，网址为 `http://d.android.com/guide/topics/manifest/uses-configuration-element.html`。

> **警告**
> 
> 请务必使用所有可用的输入方法类型测试您的应用程序，因为并非所有设备都支持所有类型。例如，电视没有触摸屏，如果您为触摸屏输入设计应用程序，您的应用将无法在电视设备上正常运行。

## 指定所需的设备功能

并非所有 Android 设备都支持每项 Android 功能。换句话说，有一些 API（及相关硬件）是 Android 设备制造商和运营商可以选择包含的。例如，并非所有 Android 设备都具有多点触控功能或相机闪光灯。

`<uses-feature>` 标记用于指定应用程序正常运行所使用的 Android 功能。这些设置仅供参考——Android 操作系统不会强制执行这些设置，但 Google Play 商店等发布渠道会使用此信息来筛选提供给特定用户的应用程序。其他应用程序也可能会检查此信息。

如果您的应用程序需要多个功能，则必须为每个功能创建一个 `<uses-feature>` 标记。例如，同时需要光线传感器和近距离传感器的应用程序需要两个标记：

```
<uses-feature android:name="android.hardware.sensor.light" />
<uses-feature android:name="android.hardware.sensor.proximity" />
```

使用 `<uses-feature>` 标记的一个常见原因是指定应用程序支持的 OpenGL ES 版本。默认情况下，所有应用程序都可与 OpenGL ES 1.0 一起使用（这是所有 Android 设备的必需功能）。但是，如果您的应用程序需要仅在较新版本的 OpenGL ES 中可用的功能（例如 2.0 或 3.0），则必须在 Android 清单文件中指定此功能。这是通过 `<uses-feature>` 标记的 `android:glEsVersion` 属性完成的。指定应用程序所需的最低 OpenGL ES 版本。如果应用程序可与 1.0、2.0 和 3.0 一起使用，请指定最低版本（这样 Google Play 商店就允许更多用户安装您的应用程序）。

有关 Android 清单文件中 `<uses-feature>` 标记的更多信息，请参阅 Android SDK 参考文档，网址为 `http://d.android.com/guide/topics/manifest/uses-feature-element.html`。

> **提示**
> 
> 如果某项功能并非应用程序正常运行所必需，那么与其为 Google Play 商店提供过滤器以限制特定设备的访问，不如在运行时检查某些设备功能，并仅在用户设备上存在这些特定功能时才允许特定的应用程序功能。这样，您可以最大限度地增加可以安装和使用您的应用程序的用户数量。要在运行时检查特定功能，请使用 `hasSystemFeature()` 方法。例如，要查看应用程序运行所在的设备是否具有触摸屏功能并返回布尔值：`getPackageManager().hasSystemFeature("android.hardware.touchscreen");`

## 指定支持的屏幕尺寸

Android 设备形状和尺寸各异。当今市场上可用的各种 Android 设备的屏幕尺寸和像素密度差异巨大。`<supports-screens>` 标记可用于指定应用程序支持哪些 Android 屏幕类型。Android 平台按尺寸（small、normal、large 和 xlarge）和像素密度（LDPI、MDPI、HDPI、XHDPI、XXHDPI 和 XXXHDPI，分别代表低、中、高、超高、超超高和超超超高密度显示屏）对屏幕类型进行分类。这些特性有效地涵盖了 Android 平台中可用的各种屏幕类型。

例如，如果应用程序支持小屏幕和普通屏幕（无论像素密度如何），则应用程序的 `<supports-screens>` 标记配置如下：

```
<supports-screens android:resizeable="true"
android:smallScreens="true"
android:normalScreens="true"
android:largeScreens="false"
android:xlargeScreens="false"
android:compatibleWidthLimitDp="320"
android:anyDensity="true" />
```

有关 Android 清单文件中 `<supports-screens>` 标记的更多信息，请参阅 Android SDK 参考文档 http://d.android.com/guide/topics/manifest/supports-screens-element.html 以及 Android 开发者指南中的屏幕支持 http://d.android.com/guide/practices/screens_support.html#DensityConsiderations。

## 其他应用程序配置设置和过滤器

您还需要了解几种其他较少使用的清单文件设置，因为 Google Play 商店也会使用它们来进行应用程序过滤：

- `<supports-gl-texture>` 标记用于指定应用程序支持的 GL 纹理压缩格式。此标记由使用图形库且仅打算与支持特定压缩格式的设备兼容的应用程序使用。有关此清单文件标记的更多信息，请参阅 Android SDK 文档 http://d.android.com/guide/topics/manifest/supports-gl-texture-element.html。

- `<compatible-screens>` 标记仅由 Google Play 商店使用，用于将您的应用程序安装限制在具有特定屏幕尺寸的设备上。Android 操作系统不会检查此标记，除非您绝对需要限制应用程序在某些设备上的安装，否则不建议使用。有关此清单文件标记的更多信息，请参阅 Android SDK 文档 http://d.android.com/guide/topics/manifest/compatible-screens-element.html。

## 在 Android 清单中注册 Activity

应用程序中的每个 Activity 必须使用 `<activity>` 标记在 Android 清单文件中定义。例如，以下 XML 片段注册了名为 SensorActivity 的 Activity 类：

```
<activity android:name=".SensorActivity" />
```

此 Activity 必须定义为 com.introtoandroid.simplehardware 包中的一个类——即 Android 清单文件中 `<manifest>` 元素指定的包。您也可以通过在 Activity 类名称中使用点作为前缀来强制执行 Activity 类的范围：

```
<activity android:name=".SensorsActivity" />
```

或者，您可以指定完整的类名：

```
<activity android:name="com.introtoandroid.simplehardware.SensorsActivity" />
```

> 警告
> 您必须为每个 Activity 定义 `<activity>` 标记，否则它将无法作为应用程序的一部分运行。开发人员实现 Activity 后忘记执行此操作的情况非常普遍。然后他们会花费大量时间排查为什么无法正常运行，只为意识到他们忘记在 Android 清单文件中注册它。

## 使用意图过滤器为您的应用程序指定主入口点 Activity

您可以通过在 Android 清单文件中使用 Android 清单标记 `<intent-filter>` 配置意图过滤器（使用 MAIN 操作类型和 LAUNCHER 类别）来将 Activity 类指定为主入口点：

例如，以下 XML 将名为 SimpleHardwareActivity 的 Activity 配置为应用程序的主启动点：

```
<activity android:name=".SimpleHardwareActivity"
    android:label="@string/app_name">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

## 配置其他意图过滤器

Android 操作系统使用意图过滤器来解析隐式意图——即不指定要启动的特定 Activity 或其他组件类型的意图。意图过滤器可以应用于 Activity、服务和广播接收器。意图过滤器声明，当此应用程序组件匹配过滤器的条件时，它能够处理或处理特定类型的意图。

不同的应用程序可以具有相同类型的意图过滤器，并能够处理相同类型的请求。事实上，这就是 Android 操作系统的“共享”功能和灵活应用程序启动系统的工作原理。例如，您可以在设备上安装多个不同的 Web 浏览器，它们都可以通过设置适当的过滤器来处理“浏览 Web”意图。

意图过滤器使用 `<intent-filter>` 标记定义，必须至少包含一个 `<action>` 标记，但也可以包含其他信息，例如 `<category>` 和 `<data>` 块。以下是可能出现在 `<activity>` 块中的示例意图过滤器块：

```
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.BROWSABLE" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:scheme="geoname" />
</intent-filter>
```

此意图过滤器定义了一个名为 VIEW 的预定义操作，即用于查看特定内容的操作。它还处理 BROWSABLE 或 DEFAULT 类别中的 Intent 对象，并使用 geoname 方案，因此当 URI 以 geoname:// 开头时，带有此意图过滤器的 Activity 可以启动以查看内容。

> **提示**
> 您可以定义特定于您的应用程序的自定义操作。如果您这样做，请务必记录这些操作，以便第三方可以使用它们。您可以随意记录这些操作：您的 SDK 文档可以提供在您的网站上，或者机密文件可以直接交给客户。

## 注册其他应用程序组件

所有应用程序组件都必须在 Android 清单文件中定义。除了 Activity 之外，所有服务和广播接收器都必须在 Android 清单文件中注册。

- 服务使用 `<service>` 标记注册。
- 广播接收器使用 `<receiver>` 标记注册。
- 内容提供程序使用 `<provider>` 标记注册。

服务和广播接收器都使用意图过滤器。如果您的应用程序充当内容提供程序，实际上是为其他应用程序公开共享数据服务，则必须使用 `<provider>` 标记在 Android 清单文件中声明此功能。

