# Using Images

An image is a file that contains a picture. Java supports pictures in several formats, including these:

+   * **GIF**: GIF is *Graphics Interchange Format*, commonly used for small images such as those used as button icons and the like.
+   * **JPEG**: The Joint Photographic Experts Group (hence the name *JPEG*) devised this format to store photographic images in compressed form. JPEG is the preferred format for larger images. Note that when images are compressed with JPEG, some of the image data is lost, resulting in a small decrease in quality.
+   * **PNG**: *PNG* is *Portable Network Graphics* format, which was designed specifically for portability and network access. You’d think that this format would be the most common in Java applications because Java, too, was designed for portability and network access. Although Java does indeed support PNG, the more popular choices are GIF and JPEG.

![](bbox=[0.14, 0.45, 0.22, 0.52])

Java does *not* directly support other common graphics-file formats, such as BMP (Windows bitmap), PCX (PC Paintbrush bitmap), and WMF (Windows Metafile Format). The easiest way to deal with this limitation is to simply convert your images to GIF, JPEG, or PNG. Programs that can do conversion are readily available. If you insist on using images in those formats, you can get third-party packages that do support other graphic file formats. Hop on the Internet, cruise to your favorite search service, and search for “Java” and the format you want to support.

# Using the ImageIcon Class

The easiest way to work with images is to use the `ImageIcon` class, which lets you load an image from a file by using a filename or URL. Then you can display it by attaching it to a label or button component or by painting it directly. The `ImageIcon` class shelters you from the details of using the `MediaTracker` class by automatically waiting for the entire image to load.

![](bbox=[0.14, 0.75, 0.22, 0.84])

Icons typically are small images used to provide visual cues about what a button does, but the `ImageIcon` class isn’t just for small images. You can use it to display large images as well, as long as you’re willing to hold up your program while the image loads. For Swing applications, the wait usually isn’t a problem. For applets, though, you may want to consider alternatives to large image files.

Table 3-1 lists the most important constructors and methods of the classes that you use to work with `ImageIcon` objects. I describe these constructors and methods in the following sections.