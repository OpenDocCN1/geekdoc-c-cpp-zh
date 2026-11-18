

background-image:
url(firstImage.jpg),
url(secondImage.gif),
url(thirdImage.png);

如果您使用简写的 background 属性，效果也是一样的：

```
background:
url(firstImage.jpg) no-repeat 0 0,
url(secondImage.gif) no-repeat 100% 0,
url(thirdImage.png) no-repeat 50% 0;
```

背景图像是一层一层叠加的，第一个声明位于最上方，仿佛它具有更高的 z-index。声明中的最后一张图像会被绘制在它前面的所有图像之下，仿佛它具有较低的 z-index。基本上，可以将图像视为按相反顺序堆叠，即最后一张图像先被绘制，而每张之前的图像则绘制在其之上。

IE8 不支持多个背景图像。如果您仍在支持 IE8，请在多个背景图像声明之前声明一个单一的背景图像。

如果您想要声明背景颜色（您应该这样做，尤其是在深色背景图像上使用浅色文本时），请将其声明在最后。使用 background-color 属性单独声明通常更简单、更易读。

提醒一下，简写的 background 属性是八个详细背景属性的简写。如果您使用简写，则声明中省略的任何详细背景属性值都将默认为该详细属性的默认（或初始）值。各种背景属性的默认值列出如下：

- background-color: transparent;
- background-image: none;
- background-position: 0 0;
- background-size: auto;
- background-repeat: repeat;
- background-clip: border-box;
- background-origin: padding-box;
- background-attachment: scroll;

我们注册表单的标题有两个背景图像。在这种情况下，我们本可以附加一张超宽图像，横跨整个表单，但没有必要！使用多个背景图像，CSS3 允许我们附加两张独立的小图像，或使用不同的背景位置将单个图像精灵附加两次。当然，这可以节省带宽，但如果标题需要拉伸，这也很有帮助；单张图像无法适应不同大小的元素。这次，我们将使用 background 简写：

```
background:
url(".../images/bg-formtitle-left.png") left 13px no-repeat,
url(".../images/bg-formtitle-right.png") right 13px no-repeat;
```

## 使用简写

在支持所有可用背景属性和简写的浏览器中，以下两条语句是等价的：

```
div {
background: url("tile.png") no-repeat scroll center
bottom / cover rgba(0, 0, 0, 0.2);
}
```

```
div {
background-color: rgba(0,0,0,0.2);
background-position: 50% 100%;
background-size: cover;
background-repeat: no-repeat;
background-clip: border-box;
background-origin: padding-box;
background-attachment: scroll;
background-image: url(form.png);
}
```

如果您声明了简写，请记住所有省略的属性都会重置为各详细属性的默认值。在同时使用简写和属性覆盖时，请记住要在详细属性之前声明简写。

## IE8 中的多个背景图像

如果您仍需要支持不支持多个背景图像的 IE8，可以利用生成的内容来访问三个钩子，用于单个背景图像：向元素添加单个背景图像，以及 :before 内容和 :after 内容，如下所示：

```
div {
position: relative;
background: url(secondImage.gif) no-repeat 100% 0;
}
div:before, div:after {
position: absolute;
top: 0; left: 0; right: 0; bottom: 0;
content: '';
}
div:after { background: url(firstImage.jpg) no-repeat 0 0; }
div:before { background: url(thirdImage.png) no-repeat 50% 0; }
```

请记住使用单冒号表示法，因为 IE8 不理解双冒号表示法。

## 背景大小

background-size 属性允许您指定背景图像的大小。在简写的 background 声明中，通过在背景位置后添加斜杠（/）来包含 background-size。这种语法对许多人来说很令人困惑。因此，许多开发者改为将 background-size 属性作为单独的声明使用。background-size 的支持相当普遍，从 IE9 开始，且从 Firefox 4 和 Android 3 开始不需要前缀。

background-size 的值可以是长度、百分比，或关键字 cover、contain 或 auto 之一，auto 为默认值。

如果您只包含一个长度或百分比值，它将定义图像的宽度，高度将设置为保持图像的宽高比。如果您希望根据图像的高度来设置大小，请使用两个值，第一个（即宽度）为 auto，第二个为高度偏好，因为第一个值是宽度，第二个值是高度。如果您有多个背景图像，请用逗号分隔每个图像的大小。

这两行的含义相同：

```
background-size: 100px auto, auto auto;
background-size: 100px, auto;
```

与所有背景属性一样，请使用逗号分隔每个声明图像的值。如果您只包含一个大小，则所有背景图像都将为该大小。如果我们想让自行车非常大，可以声明：

```
background-size: 100px auto, cover;
```

默认情况下，背景图像的大小即为图像的实际大小。有时图像比其容器稍小或稍大。您可以以像素（如所示）或百分比定义背景图像的大小，也可以使用 contain 或 cover 关键字。

contain 值会在保持宽高比的同时缩放图像，这可能会留下未覆盖的空间。cover 值会缩放图像以完全覆盖元素，同时也保持图像的宽高比。如果背景图像的宽高比与元素不同，这可能会导致图像被裁剪。

> ### 背景图像性能
> 
> 就性能而言，如果可能，最好将 auto 与 background-size 属性一起使用，尤其是在进行动画时。所有其他值都需要对图像进行两次解码，其中 cover 耗时最长且占用 CPU 最多。

## 使用 HiDPI 设备

background-size 属性对于像素密度不同的设备非常有用，例如许多移动设备和 Apple 笔记本电脑等 HiDPI 设备，它们的像素密度比普通廉价笔记本电脑或显示器高四倍。为了防止为旧设备设计的页面看起来太小，这些 HiDPI 设备上的浏览器表现得好像它们拥有普通显示屏一样。例如，iPhone 5 的屏幕分辨率为 640x960，但表现得好像它拥有 320x480 的显示屏。在这台设备上，CSS 中的每个像素对应四个屏幕像素。图像会被放大以补偿，但这意味着它们有时看起来会比显示的文本粗糙一些。

为解决这个问题，您可以向 HiDPI 设备提供更高分辨率的图像。例如，如果我们要为 iPad 提供一张自行车的高分辨率图像，它的尺寸将是 744x90px 而不是 372x45px。但是，我们实际上并不希望它大两倍！我们只希望它占用 37x45px 的空间。我们可以使用 background-size 来确保高分辨率图像仍然占用适当的空间：

```
background-size: 37px 45px, cover;
```

在这种情况下，您可以使用媒体查询根据视口大小和像素密度定义哪个设备接收什么，使用 min-resolution 替代 min-device-pixel-ratio：

```
<link rel="stylesheet" media="screen and (max-device-width: 520px) and (min-resolution: 2dppx)" />
```

## 背景知识

CSS3 背景和渐变就介绍到这里。在下一章中，我们将探讨变换、动画和过渡。这些功能允许您为页面添加动态效果和动作，而无需依赖占用带宽和处理器的 JavaScript。

