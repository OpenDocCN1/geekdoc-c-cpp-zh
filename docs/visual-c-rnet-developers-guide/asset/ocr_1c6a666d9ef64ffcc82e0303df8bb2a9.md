course, you only get this support when working with the .NET Framework. The Windows API still limits you to the graphics formats of the past, such as bitmap (BMP), cursor (CUR), and icon (ICO).

Note

At the time of this writing, Visual Studio .NET support of a non-native graphics format such as GIF and JPG is less than perfect. The IDE loads the image as a custom resource and refuses to display it as anything but hexadecimal data. While this limitation doesn't keep you from using the image in your application, it does mean you can't see the image in the IDE. If you plan to work with non-native types, you must use a third party editor to create the image.

One of the more important features for all users of Visual Studio .NET are the enhanced drawing features found in the IDE. Figure 4-1 shows a typical example of an icon for Visual Studio .NET. Notice that this icon is in 256 colors. You can also choose higher and lower color depths (up to 32-bit color). Visual Studio .NET supports 16x16, 32x32, and the new 48x48 pixel icons. You also have the option to create the usual cursors and bitmaps. We discussed these capabilities as part of the “Working with Resources” section in Chapter 2.

![](bbox=[0.205, 0.38, 0.625, 0.62])

Figure 4-1: The Visual Studio .NET IDE provides better graphics drawing capabilities than previous versions.

The term bitmap is more generic in Visual Studio .NET than in previous versions of the product. You can now use BMP, Device Independent Bitmap (DIB), GIF, JPG, JPEG files as bitmaps, which makes Visual Studio .NET far more flexible. The only problem with the bitmap support is that it supports only single image files. You can’t place an animated GIF within your application. We will discuss a technique for getting around the animated graphic problem in the “Animation Techniques Using GIF Files” section of the chapter.

# Using Image Editor

Given the advanced drawing features found in Visual Studio .NET, you might wonder why anyone would require an external editor. Image Editor is a tool of convenience. It enables you to create new graphics without starting the Visual Studio .NET IDE. (The memory footprint difference between the two products is substantial.) In addition, the graphics you create with Image Editor will work with every version of Visual Studio and Windows. You’ll