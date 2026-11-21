+   • socket.io: full client and server library

See Chapter 11 and Chapter 16 for WebSocket examples using the ws library.

# Images

Node.js applications can create, examine, and modify images in most popular formats (JPG, GIF, PNG, etc.) Packages typically provide options to resize, crop, flip, and rotate, or apply filters such as sharpening, blurring, greyscale, and opacity. Popular options include:

+   • jimp: scaling, flipping, filters, and pixel analysis
+   • image-js: Node.js and browser image manipulation
+   • sharp: fast image conversion
+   • imagemin: image minification

The following example uses jimp to load an image, convert it to greyscale, reduce the width and height by 50%, and output the modified version:

```
import Jimp from 'jimp';
Jimp.read('one.png').then(image => {
    image
    .greyscale()
    .scale(0.5)
    .write('one-bw-small.png');
});
```

# Email

![](bbox=[0.11, 0.71, 0.36, 0.84])

The most popular Node.js package for sending email is Nodemailer. The following code sends a single email via an SMTP account: