# Output a File

+   - We can dump the image memory out "as is" as a raw image file. But viewing software doesn't know the dimensions or channel count.
+   - We can use a simple, well-known file format to add this information ahead of the data. PPM ("Portable Pixel Map") is one of the simplest that is supported by viewers.

Let's use PPM. It has a typical structure of a header containing the file type and dimensions and then a body containing the image data. The header is in ASCII (American Standard Code for Information Interchange) text. That means when we write P6 at the top it's 2 bytes. The ASCII code for 'P', and then the ASCII code for '6'. Not the value 6! This is a convention with binary files, 2 or 3 ASCII code bytes at the start to indicate what type of file it is.

![](bbox=[0.06, 0.43, 0.94, 0.74])

Figure 2.2. The PPM P6 format has an ASCII header (strings) and a binary body (our image data array).

I start by finding the file format specifications online. Wikipedia sometimes documents these quite well. Our image is 3-channel RGB, which you can see in the specification is the case for P3 (ASCII) and P6 (binary) types, with file extension .ppm. Let's use the binary format - P6. Our image data is already