

## 在 XML 中定义维度资源

维度值使用 <dimen> 标记，表示名称/值对。

维度资源在 res/values 项目目录下的 XML 中定义，并在构建时编译到应用程序包中。

支持的维度单位如表 6.5 所示。

这是一个名为 res/values/dimens.xml 的简单维度资源文件示例：

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <dimen name="FourteenPt">14pt</dimen>
    <dimen name="OneInch">1in</dimen>
    <dimen name="TenMillimeters">10mm</dimen>
    <dimen name="TenPixels">10px</dimen>
</resources>
```

### 注意

通常，dp 用于布局和图形，而 sp 用于文本。设备的默认设置通常会使 dp 和 sp 相同。但是，因为用户可以控制以 sp 为单位的文本大小，因此对于字体布局大小很重要的文本（例如标题），不应使用 sp。相反，它适用于用户设置可能很重要的内容文本（例如面向视力障碍人士的超大字体）。

## 以编程方式使用维度资源

维度资源只是浮点数值。getDimension() 方法检索名为 textPointSize 的维度资源：

```
float myDimension =
getResources().getDimension(R.dimen.textPointSize);
```

### 表 6.5 支持的维度单位测量

| 计量单位 | 描述 | 所需资源标记 | 示例 |
| :--- | :--- | :--- | :--- |
| 像素 | 实际屏幕像素 | px | 20px |
| 英寸 | 物理测量 | in | 1in |
| 毫米 | 物理测量 | mm | 1mm |
| 磅 | 常用字体测量单位 | pt | 14pt |
| 与屏幕密度无关的像素 | 相对于 160dpi 屏幕的像素（首选用于维度屏幕兼容性） | dp | 1dp |
| 与缩放无关的像素 | 最适合可缩放字体显示 | sp | 14sp |

### 警告

为应用程序选择维度单位时需谨慎。如果您计划面向具有不同屏幕尺寸和分辨率的多种设备，则应大量依赖更具可扩展性的维度单位，如 dp 和 sp，而不是像素、磅、英寸和毫米。

## 可绘制资源

Android SDK 支持多种不同类型的可绘制资源，用于管理项目所需的不同类型的图形文件。这些资源类型也有助于管理项目可绘制文件的呈现。表 6.6 列出了您可以定义的一些不同类型的可绘制资源。

## 使用简单可绘制对象

您可以使用可绘制资源类型指定简单的彩色矩形，然后将其应用于其他屏幕元素。这些可绘制资源类型在特定的涂料颜色中定义，类似于颜色资源的定义方式。

## 在 XML 中定义简单可绘制资源

简单可绘制资源在 res/values 项目目录下的 XML 中定义，并在构建时编译到应用程序包中。可绘制资源使用 `<drawable>` 标记，表示名称/值对。以下是名为 res/values/drawables.xml 的简单可绘制资源文件示例：

```
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <drawable name="red_rect">#F00</drawable>
</resources>
```

### 表 6.6 不同的可绘制资源

| 可绘制类 | 描述 |
|---|---|
| ShapeDrawable | 几何形状，例如圆形或矩形 |
| ScaleDrawable | 定义可绘制对象的缩放 |
| TransitionDrawable | 用于在可绘制对象之间交叉淡入淡出 |
| ClipDrawable | 用于裁剪可绘制对象区域的可绘制对象 |
| StateListDrawable | 用于定义可绘制对象的不同状态，例如按下或选中 |
| LayerDrawable | 可绘制对象数组 |
| BitmapDrawable | 位图图形文件 |
| NinePatchDrawable | 可拉伸的 PNG 文件 |

虽然这可能有点令人困惑，但您也可以创建描述其他 Drawable 子类（例如 ShapeDrawable）的 XML 文件。可绘制 XML 定义文件与图像文件一起存储在项目的 res/drawable 目录中。这与存储 <drawable> 资源不同，后者是可绘制资源。如前所述，ShapeDrawable 资源存储在 res/values 目录中。

以下是文件 res/drawable/red_oval.xml 中描述的一个简单 ShapeDrawable：

```
<?xml version="1.0" encoding="utf-8"?>
<shape xmlns:android="http://schemas.android.com/apk/res/android"
    android:shape="oval">
  <solid android:color="#FF00"/>
</shape>
```

当然，我们不需要指定大小，因为它会自动缩放到所放置的布局中，类似于任何矢量图形格式。

## 以编程方式使用简单可绘制资源

使用 <drawable> 定义的可绘制资源只是给定颜色的矩形，由 Drawable 子类 ColorDrawable 表示。从 Android Marshmallow 6.0 API 级别 23 开始，您应该使用 ContextCompat 类来访问可绘制资源，并将应用程序上下文作为第一个参数传入。以下代码检索名为 redDrawable 的 ColorDrawable 资源：

```
ColorDrawable myDraw = (ColorDrawable) ContextCompat.
    getDrawable(context, R.drawable.redDrawable);
```

> **注意**
> 
> 要了解如何为特定类型的可绘制对象定义 XML 资源，以及如何在代码中访问不同类型的可绘制资源，请参阅 http://d.android.com/guide/topics/resources/drawable-resource.html 上的 Android 文档。

> **提示**
> 
> 使用 res/mipmap/ 目录存放应用程序启动器图标。过去，应用程序启动器图标存储在 drawables 目录中，但现在 mipmap 文件夹是这些资源的最佳实践位置。

## 使用图像

应用程序通常包含图标和图形等视觉元素。Android 支持多种图像格式，可以直接作为资源包含在您的应用程序中。这些图像格式如表 6.7 所示。

### 表 6.7 Android 支持的图像格式

| 支持的图像格式 | 描述 | 所需扩展名 |
|---|---|---|
| 可移植网络图形 (PNG) | 首选格式（无损） | .png |
| 九宫格可拉伸图形 | 首选格式（无损） | .9.png |
| 联合照片专家组 (JPEG) | 可接受格式（有损） | .jpg, .jpeg |
| 图形交换格式 (GIF) | 不鼓励的格式 | .gif |
| WebP (WEBP) | Android 4.0+ | .webp |

这些图像格式都得到 Adobe Photoshop、GIMP 和 Microsoft Paint 等流行图形编辑器的良好支持。将图像资源添加到项目中非常简单。只需将图像资产拖入 res/drawable 资源目录层次结构中，它就会自动包含在应用程序包中。

> 警告
> 所有资源文件名必须为小写且简单（仅限字母、数字和下划线）。此规则适用于所有文件，包括图形。

## 使用九宫格可拉伸图形

Android 设备屏幕（无论是智能手机、平板电脑、可穿戴设备、电视还是汽车显示屏）尺寸各异。使用可拉伸图形非常方便，可以让单个图形适当缩放以适应不同的屏幕尺寸、方向或文本长度。这可以为您或您的设计师节省为许多不同屏幕尺寸创建图形的大量时间。

Android 出于此目的支持九宫格可拉伸图形。九宫格图形只是定义了补丁（即图像的区域）以适当缩放的 PNG 图形，而不是将整个图像作为一个单元进行缩放。通常，中心段是透明的或具有用作背景的纯色，因为它是被拉伸的部分。因此，九宫格图形的常见用途是创建框架和边框。只需要角部稍多一点，因此一个非常小的图形文件可以用于为任何大小的图像或 View 控件添加框架。

九宫格可拉伸图形可以使用 Android SDK tools 目录中包含的 draw9patch 工具从 PNG 文件创建。我们将在第 13 章“设计兼容应用程序”中详细介绍兼容性和九宫格图形的使用。

## 以编程方式使用图像资源

图像资源只是另一种称为 BitmapDrawable 的可绘制对象。大多数时候，您只需要图像的资源 ID 即可将其设置为用户界面控件上的属性。

例如，如果我们将图形文件 flag.png 放入 res/drawable 目录，并将 ImageView 控件添加到主布局中，我们就可以与该控件进行交互

