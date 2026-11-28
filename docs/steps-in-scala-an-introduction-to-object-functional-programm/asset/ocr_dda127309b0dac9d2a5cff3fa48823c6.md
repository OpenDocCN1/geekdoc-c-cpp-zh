```
val out = new java.io.FileOutputStream("bitchaos.pbm")
out.write(("P4\n480 480\n").getBytes())
var w=0; var bits=""; var n = 5
for ( b <- 1 to 480; v <- 1 to 480) {
k += 1
var iprod = h*b*w
var test2 = iprod.toBinaryString
var pad = ""
for ( _ <- test2.length to 27) pad += "0"
test2 = pad + test2
bits = bits.concat(test2.charAt(n+7).toString)
if (k == 8) {
out.write(java.lang.Integer.parseInt(bits,2) & 0xFF)
k = 0; bits = ""
}
}
out.close()
```

Figure 6.15 The code that created the image shown in Figure 6.14. Note that 27 is the number of digits of the binary representation of 480^3.

Exercise 6.7 Write a Scala program that will create a gray scale version of the image shown in Figure 6.13.

Exercise 6.8 There is a bug in the two programs presented in this section so far. Find the bug and fix the programs accordingly.

The term JPEG is a commonly used method of compression for photographic images. This compression method is used in a number of image file formats including JPEG/Exif (used by digital cameras, etc.) and JPEG/JFIF (used for storing and transmitting photographic images on the Web). The term PNG (Portable Network Graphics) refers to an open, extensible image format with lossless compression. Basically, the PNG format was designed to replace the older and simpler GIF format and thus it is widely used in the Web. Scala can read and write JPEG/JFIF and PNG files. In the rest of this section we will show how to create simple and complex images in these image formats.

Let us start with a simple example, which will form the basis of our explorations. The code snippet that follows shows exactly what is needed to create a JPEG file:

```
var rendImage = CreateImage
try {
val file = new java.io.File("newimage.jpg")
javax.imageio.ImageIO.write(rendImage, "jpg", file)
} catch {
```