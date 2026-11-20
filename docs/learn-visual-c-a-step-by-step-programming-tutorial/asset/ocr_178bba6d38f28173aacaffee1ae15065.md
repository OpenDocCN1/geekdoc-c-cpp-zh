![](bbox=[0.492, 0.011, 0.768, 0.218])

It will be displayed in the picture box on our form:

To set the **Image** property at run-time, you use the **FromFile** method associated with the **Image** object. As an example, to load the file c:\sample\myfile.bmp into a picture box name picExample, the proper code is: `picExample.Image = Image.FromFile("c:\sample\myfile.bmp");` The argument in the **Image.FromFile** method must be a legal, complete path and file name, or your program will stop with an error message.

To clear an image from a picture box control at run-time, simply set the corresponding Image property to **null** (a C# keyword). This disassociates the Image property from the last loaded image. For our example, the code is: `picExample.Image = null;`

The **SizeMode** property dictates how a particular image will be displayed. There are four possible values for this property: **Normal**, **CenterImage**, **StretchImage**, **AutoSize**. The effect of each value is:

| SizeMode | Effect |
|---|---|
| Normal | Image appears in original size. If picture box is larger than image, there will be blank space. If picture box is smaller than image, the image will be cropped. |
| CenterImage | Image appears in original size, centered in picture box. If picture box is larger than image, there will be blank space. If picture box is smaller than image, image is cropped. |
| StretchImage | Image will 'fill' picture box. If image is smaller than picture box, it will expand. If image is larger than picture box, it will scale down. Bitmap and icon files do not scale nicely. Metafiles, JPEG and GIF files do scale nicely. |
| AutoSize | Reverse of StretchImage - picture box will change its dimensions to match the original size of the image. Be forewarned – metafiles are usually very large! |
| Zoom | Similar to StretchImage. The image will adjust to fit within the picture box, however its actual height to width ratio is maintained. |

Notice picture box dimensions remain fixed for **Normal**, **CenterImage**, **StretchImage**, and **Zoom SizeMode** values. With **AutoSize**, the picture box will grow in size. This may cause problems at run-time if your form is not large enough to 'contain' the picture box.