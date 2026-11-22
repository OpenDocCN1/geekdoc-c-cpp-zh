
### Figure 10-9 Using an image as a texture for a cube

![](img/ba609b5db0c9a3d72a83f052078e6400_115_0.png)

For Cocoa, you need to provide a bitmap representation. You can create an NSBitmapImageRep object from the contents of an NSView object. You can use the Image I/O framework (see CGImageSource Reference). This framework has support for many different file formats, floating-point data, and a variety of color spaces. Furthermore, it is easy to use. You can import image data as a texture simply by supplying a CFURL object that specifies the location of the texture. There is no need for you to convert the image to an intermediate integer RGB format.

## Creating a Texture from a Cocoa View

You can use the NSView class or a subclass of it for texturing in OpenGL. The process is to first store the image data from an NSView object in an NSBitmapImageRep object so that the image data is in a format that can be readily used as texture data by OpenGL. Then, after setting up the texture target, you supply the bitmap data to the OpenGL function glTexImage2D. Note that you must have a valid, current OpenGL context set up.

> Note: You can't create an OpenGL texture from image data that's provided by a view created from the following classes: NSProgressIndicator, NSMovieView, and NSOpenGLView. This is because these views do not use the window backing store, which is what the method initWithFocusedViewRect: reads from.

### Listing 10-3 Building an OpenGL texture from an NSView object

```
- (void)myTextureFromView:(NSView *)theView
textureName:(GLuint *)texName
{
    NSBitmapImageRep *bitmap = [theView bitmapImageRepForCachingDisplayInRect:[theView visibleRect]];
    int samplesPerPixel = 0;
    [theView cacheDisplayInRect:[theView visibleRect] toBitmapImageRep:bitmap];
    // 2
    samplesPerPixel = [bitmap samplesPerPixel]; // 3
    glPixelStorei(GL_UNPACK_ROW_LENGTH, [bitmap bytesPerRow] / samplesPerPixel); // 4
    glPixelStorei(GL_UNPACK_ALIGNMENT, 1); // 5
    if (*texName == 0) // 6
    {
        glGenTextures(1, texName);
        glBindTexture(GL_TEXTURE_RECTANGLE_ARB, *texName); // 7
        glTexParameteri(GL_TEXTURE_RECTANGLE_ARB,
            GL_TEXTURE_MIN_FILTER, GL_LINEAR); // 8
    }
    if ([bitmap isPlanar] &&
        (samplesPerPixel == 3 || samplesPerPixel == 4)) { // 9
        glTexImage2D(GL_TEXTURE_RECTANGLE_ARB,
            0,
            samplesPerPixel == 4 ? GL_RGBA8 : GL_RGB8,
            [bitmap pixelsWide],
            [bitmap pixelsHigh],
            0,
            samplesPerPixel == 4 ? GL_RGBA : GL_RGB,
            GL_UNSIGNED_BYTE,
            [bitmap bitmapData]);
    } else {
        // Your code to report unsupported bitmap data
    }
}
```

Here's what the code does:

- 1. Allocates an NSBitmapImageRep object.
- 2. Initializes the NSBitmapImageRep object with bitmap data from the current view.
- 3. Gets the number of samples per pixel.
- 4. Sets the appropriate unpacking row length for the bitmap.
- 5. Sets the byte-aligned unpacking that's needed for bitmaps that are 3 bytes per pixel.
- 6. If a texture object is not passed in, generates a new texture object.
- 7. Binds the texture name to the texture target.
- 8. Sets filtering so that it does not use a mipmap, which would be redundant for the texture rectangle extension.
- 9. Checks to see if the bitmap is nonplanar and is either a 24-bit RGB bitmap or a 32-bit RGBA bitmap. If so, retrieves the pixel data using the bitmapData method, passing it along with other appropriate parameters to the OpenGL function for specifying a 2D texture image.

## Creating a Texture from a Quartz Image Source

Quartz images (CGImageRef data type) are defined in the Core Graphics framework (ApplicationServices/CoreGraphics.framework/CGImage.h) while the image source data type for reading image data and creating Quartz images from an image source is declared in the Image I/O framework (ApplicationServices/ImageIO.framework/CGImageSource.h). Quartz provides routines that read a wide variety of image data.

To use a Quartz image as a texture source, follow these steps:

- 1. Create a Quartz image source by supplying a CFURL object to the function CGImageSourceCreateWithURL.
- 2. Create a Quartz image by extracting an image from the image source, using the function CGImageSourceCreateImageAtIndex.
- 3. Extract the image dimensions using the function CGImageGetWidth and CGImageGetHeight. You’ll need these to calculate the storage required for the texture.
- 4. Allocate storage for the texture.
- 5. Create a color space for the image data.
- 6. Create a Quartz bitmap graphics context for drawing. Make sure to set up the context for pre-multiplied alpha.
- 7. Draw the image to the bitmap context.
- 8. Release the bitmap context.
- 9. Set the pixel storage mode by calling the function glPixelStorei.
- 10. Create and bind the texture.
- 11. Set up the appropriate texture parameters.
- 12. Call glTexImage2D, supplying the image data.
- 13. Free the image data.

### Listing 10-4 Using a Quartz image as a texture source

```
CGImageSourceRef myImageSourceRef = CGImageSourceCreateWithURL(url, NULL);
CGImageRef myImageRef = CGImageSourceCreateImageAtIndex(myImageSourceRef, 0, NULL);
GLint myTextureName;
size_t width = CGImageGetWidth(myImageRef);
size_t height = CGImageGetHeight(myImageRef);
CGRect rect = CGRectMake(0, 0, width, height);
void *myData = calloc(width * 4, height);
CGColorSpaceRef space = CGColorSpaceCreateDeviceRGB();
CGContextRef myBitmapContext = CGBitmapContextCreate(myData,
    width, height, 8,
    width * 4, space,
    kCGBitmapByteOrder32Host |
    kCGImageAlphaPremultipliedFirst);
CGContextSetBlendMode(myBitmapContext, kCGBlendModeCopy);
CGContextDrawImage(myBitmapContext, rect, myImageRef);
CGContextRelease(myBitmapContext);
glPixelStorei(GL_UNPACK_ROW_LENGTH, width);
glPixelStorei(GL_UNPACK_ALIGNMENT, 1);
glGenTextures(1, &myTextureName);
glBindTexture(GL_TEXTURE_RECTANGLE_ARB, myTextureName);
glTexParameteri(GL_TEXTURE_RECTANGLE_ARB,
    GL_TEXTURE_MIN_FILTER, GL_LINEAR);
glTexImage2D(GL_TEXTURE_RECTANGLE_ARB, 0, GL_RGBA8, width, height,
    0, GL_BGRA_EXT, GL_UNSIGNED_INT_8_8_8_8_REV, myData);
free(myData);
```

For more information on using Quartz, see Quartz 2D Programming Guide, CGImage Reference, and CGImageSource Reference.

## Getting Decompressed Raw Pixel Data from a Source Image

You can use the Image I/O framework together with a Quartz data provider to obtain decompressed raw pixel data from a source image, as shown in Listing 10-5. You can then use the pixel data for your OpenGL texture. The data has the same format as the source image, so you need to make sure that you use a source image that has the layout you need.

Alpha is not premultiplied for the pixel data obtained in Listing 10-5, but alpha is premultiplied for the pixel data you get when using the code described in “Creating a Texture from a Cocoa View” (page 116) and “Creating a Texture from a Quartz Image Source” (page 118).

### Listing 10-5 Getting pixel data from a source image

```
CGImageSourceRef myImageSourceRef = CGImageSourceCreateWithURL(url, NULL);
CGImageRef myImageRef = CGImageSourceCreateImageAtIndex(myImageSourceRef, 0, NULL);
CFDataRef data = CGDataProviderCopyData(CGImageGetDataProvider(myImageRef));
void *pixelData = CFDataGetBytePtr(data);
```

## Downloading Texture Data

A texture download operation uses the same data path as an upload operation except that the data path is reversed. Downloading transfers texture data, using direct memory access (DMA), from VRAM into a texture that can then be accessed directly by your application. You can use the Apple client range, texture range, and texture rectangle extensions for downloading, just as you would for uploading.

To download texture data using the Apple client storage, texture range, and texture rectangle extensions:

- Bind a texture name to a texture target.

- Set up the extensions
