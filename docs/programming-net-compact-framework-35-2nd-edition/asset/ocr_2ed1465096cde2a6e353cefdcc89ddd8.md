# TABLE 11.9: Sources for Bitmaps and Associated Bitmap Class Constructors

| Source | Constructor Parameters | Comments |
| :--- | :--- | :--- |
| An external image file | (String) | Provides the path to the bitmap in the file system |
| A portion of a file | (Stream) | Uses the FileStream class to open the file and move the seek position to the first byte of the bitmap |
| Data in memory | (Stream) | Uses the MemoryStream class to assemble the bitmap bits as a byte array |
| A resource | (Stream) | Reads bitmap data from a managed resource created as an untyped manifest resource |
| An existing bitmap | (Image) | Copies an existing bitmap |
| An empty bitmap | (int,int) | Specifies the width and height of the empty bitmap |

# 11.3.3.3 Creating an Empty Bitmap

One way to create a bitmap is to specify the desired dimensions of the bitmap to the following constructor in the Bitmap class:

```
public Bitmap(
    int width,
    int height);
```

This constructor creates a bitmap in program memory with the specified size. This is the quickest and easiest way to create a bitmap, but the empty (i.e., all-black) image means you must draw into the bitmap before displaying its contents. You might call this a scratch space or double-buffer bitmap because it provides an off-screen drawing surface for doodling, just like scratch paper. The term double-buffer refers to a technique of creating smooth graphics effects by doing complex drawing off-screen and sending the resulting output to the display screen with a single, fast drawing operation. Let's use a bitmap created with this constructor.

After creating the bitmap itself, a program typically obtains a Graphics object for the bitmap. As we mentioned earlier in this chapter, we need a Graphics object for any type of drawing. We obtain a Graphics object for the bitmap by calling the FromImage method of the Bitmap class. Before