You see how to use scene mode later in the barcode example program. It is best to use an appropriate scene mode, when available, for the type of image being captured if that is known, because you can expect that the camera manufacturer made reasonable choices for the scene type. For example, SCENE_MODE_FIREWORKS would turn off the flash and set for maximum exposure time. SCENE_MODE_PARTY would turn flash to FLASH_MODE_RED_EYE and set focus settings to take portraits and group shots.

# ## GPS

Images captured and stored in files in Android have embedded GPS coordinates, which is useful for integration with map applications on the web. The setGps* calls enable you to control the GPS values written to the images.

# ## Color Effects

For entertainment purposes, some cameras allow the color values in the image to be manipulated in various ways, such as giving everything a sepia tone, or making it look like a photographic negative. These modes are of little use for the purposes of this chapter.

# # CREATING A SIMPLE BARCODE READER

Now it’s time to have some fun and build an interesting image processing application. Image processing is much easier when your application is trying to interpret something that “wants” to be interpreted, and the most common thing that is designed to be interpreted with image processing techniques is a barcode. BarcodeReaderActivity is a complete application that captures a camera preview image, decodes it, and attempts to read an EAN-13 barcode (the most common kind of barcode) from it.

BarcodeReaderActivity includes four interesting features not previously discussed:

+   - Decoding the barcode
+   - Autofocus
+   - Processing — not just displaying — the camera preview image
+   - Detecting the barcode and extracting it for decoding

The following sections explore each of these features in turn.

# ## Understanding Barcodes

You’ve seen barcodes on many products. The most common kind of barcode, the one-dimensional barcode, consists of a number of vertical black and white stripes. EAN-13 barcodes, which are officially called International Article Numbers (originally “International” was “European”), encode 13 decimal digits. They are a superset of the Universal Product Code (UPC) barcodes used in the United States, so the example barcode reader will work for UPC codes, too. Such barcodes are typically used to identify a product by number.

In EAN-13 barcodes, each of the 13 digits, except the first (discussed later), is encoded with seven vertical bars (referred to here and in code comments as elementary bars), each of which can be white or black. There’s no spacing between bars, so two adjacent bars of the same color look like one wide