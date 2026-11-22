
Figure 4.1 shows the process of how a static image is rendered on the screen from a graphic file stored on a storage device.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_129_0.png)

Figure 4.1 – The process behind displaying an image on the screen

In Figure 4.1, the image is first loaded from secondary storage (e.g., a hard drive or the cloud) into system memory by the CPU, then uploaded into the GPU’s video memory (VRAM) as a texture.

VRAM is split into display memory, which drives what appears on the screen, and offscreen memory for textures and other rendering data. To show the image, the GPU copies its pixel data from the texture into display memory via a **bitblt (bit-block transfer)**, a fundamental operation for moving pixel blocks between memory locations.

Consequently, rendering a 2D image relies on coordination between the CPU and GPU to move image data efficiently.

The Demo4TexOps project features a set of 2D graphics-related sample code, with each feature implemented and demonstrated in an inherited Entity class. The base class is relatively simple, as we saw in Chapter 2:

```
class Entity {
    public:
        virtual void Create() = 0;
        virtual void Update(float elapsedTime) {};
        virtual void Draw2D() = 0;
        virtual void Release() = 0;
        bool isReady;
        string title;
        string description;
        Entity();
};
```

With each demo, we create and load the necessary resources by overriding the Create() function in the above base class.

The main application class, Demo4TexOps, is responsible for creating an array of demo entities and running from the first one to the last sequentially. You can press the enter key or the mouse's left button to switch to the next demo.

The first demo entity is the SimpleDrawTextureDemo class. This demo shows how to use Knight to perform the above process to load and display an image. As we mentioned previously, we need to first load the image into system memory and then upload it into video memory to store as a texture. This part is handled in the Create() function in SimpleDrawTextureDemo:

```
void SimpleDrawTextureDemo::Create()
{
    Image art = LoadImage("resources/textures/demoart.png");
    texture = LoadTextureFromImage(art);
    UnloadImage(art);
    isReady = true;
}
```

In the above code, Image is a data structure provided by Knight to store graphic file data in the system memory. The next step is to use LoadTextureFromImage() to decode and upload the image data into VRAM as a Texture2D format resource.

You do not need to keep a copy of image data in system memory once you have a texture ready in VRAM. Unless you foresee any special need to re-upload the same image data into VRAM soon, it's good practice to call UnloadImage() to release the system memory no longer needed.

Before we leave the Create() function, we set the isReady variable to true. This lets the main application class know if it needs to call the Create() function to ensure the resources are all ready to run the demo class.

The counterpart of the Create() function is the Release() function. It ensures resources are properly released and the status is updated:

```
void SimpleDrawTextureDemo::Release()
{
    UnloadTexture(texture);
    isReady = false;
}
```

The actual action to draw the texture onscreen is executed in the Draw2D() function:

```
void SimpleDrawTextureDemo::Draw2D()
{
    Vector2 position = {(float)(SCREEN_WIDTH - texture.width) / 2.0f,
                        (float)(SCREEN_HEIGHT - texture.height) / 2.0f};
    DrawTextureV(texture, position, WHITE);
}
```

Here, we use raylib's texture drawing function, DrawTextureV(). It takes the texture that needs to be drawn, the screen coordinate position (the top-left side of the texture), and the color to blend with the texture to render the result on the screen.

Since DrawTextureV() uses the top-left corner of the texture as its drawing origin, we need to calculate the appropriate position if we want to center the image on the screen. In Knight, two constants, SCREEN_WIDTH and SCREEN_HEIGHT, define the dimensions of the application window. The Texture2D structure in raylib includes width and height, which represent the dimensions of the texture. To find the correct top-left position for centering the texture, we subtract the texture's width from SCREEN_WIDTH and divide by 2 to get the x-coordinate; the same calculation applies to the y-coordinate using SCREEN_HEIGHT and the texture's height.

The result is shown in Figure 4.2:

![](img/175d555d71dc6eb73bedfa229b3f8dfe_132_0.png)

Figure 4.2 - Running SimpleDrawTextureDemo to draw a texture at the center of the screen

For optimal performance, pre-load as many required textures into GPU memory, minimizing the need for repeated uploads. However, because GPU memory is limited, overusing it prompts the driver to swap or discard textures, harming performance. Careful planning of memory usage—particularly texture sizes and formats—ensures your scene stays within typical GPU limits while still looking visually rich.

## Choosing an appropriate texture format

When creating textures, we can specify their format. The format determines how individual pixels are stored and whether compression is used. We know that a screen is composed of pixels, and each pixel stores the values for the red, green, and blue channels, possibly including an additional transparency value. Figure 4.3 shows the common pixel formats supported by Knight and the memory they consume.

The most common highest-quality format is the 32-bit full-color R8G8B8A8 format, but often, depending on the use case, we can use formats that are more memory-efficient.

Of course, this is entirely dependent on the source art. For cartoonish or anime/manga style drawing, it might use a smaller number of colors than a photo-realistic image.

For example, if an image is used as a graphics mask, each pixel might only need one bit to represent whether it should be drawn. For images with fewer or simpler colors, a format like R5G6B5 (five bits for red and blue/six bits for green) might be sufficient. It instantly reduces 50% of the texture memory.

![](img/175d555d71dc6eb73bedfa229b3f8dfe_133_0.png)

Modern GPUs also support various compressed texture formats to store more graphical data in video memory. These are called lossy compression formats because they reduce the memory required by sacrificing subtle details that are difficult for the human eye to perceive. In fast-paced games, losing some visual details often isn't a problem. Below are some common compressed texture formats:

| Format | Description |
| :--- | :--- |
| DXT1 (*.dds) | Offers the highest compression ratio but does not support alpha channels (transparency), or it uses a 1-bit alpha (transparent or opaque). It compresses images in roughly a 6:1 ratio. |
| DXT3 (*.dds) | Supports explicit alpha, which means it stores transparency information without additional interpolation, giving better control over alpha blending. It's useful for textures where the alpha channel doesn't have smooth transitions. |
| DXT5 (*.dds) | Similar to DXT3 but with interpolated alpha, allowing for more flexible and nuanced transparency. This format is great for textures with gradients in transparency (e.g., smoke, fog). |
| ETC1 | Designed for RGB textures (no alpha channel), ETC1 provides good compression for mobile platforms. It is often used where transparency isn't needed. |
| ETC2 | Extends ETC1 by adding support for transparency (RGBA textures), offering better image quality and compression efficiency for modern mobile applications. |
| ASTC | It allows for a variable bit rate (from 4 bits per pixel to 12 bits per pixel), meaning developers can choose the best trade-off between image quality and memory usage for each texture. It also supports both RGB and RGBA textures and can efficiently compress textures with fine details or complex color gradients. ASTC is also highly scalable and can handle different levels of detail (LOD) in real-time rendering. |
| ATC_RGB<br>ATC_RGBA | ATC is used on Qualcomm's Adreno GPUs, which are common in many Android devices. It supports both RGB and RGBA textures. |
| Crunch | Crunch is a format used in Unity and other game engines for compressing textures, especially for WebGL or mobile games. It allows for higher compression ratios while maintaining acceptable visual fidelity by combining DXT and ETC formats with additional compression. |
