Note The Kinect for Windows SDK is compatible with both Windows 7 and Windows 8 and with x86 and x64 architectures.

As you can see, the streams are transmitted to the PC using a USB hub. The NUI API collects raw data and presents it to applications. But the SDK also integrates in Windows through standard components including

+   - Audio, speech, and media API to use with applications such as the Microsoft Speech SDK.
+   - DirectX Media Object (DMO) to use with applications such as DirectShow or Media Foundation.

Let's have a look at each stream and its related data provided by the Kinect for Windows SDK.

# # The video stream

Obviously, the first data provided by the Kinect sensor is the video stream. Although it functions as a 3D camera, at its most basic level, Kinect is a standard camera that can capture video streams using the following resolutions and frame rates:

+   - 640 × 480 at 30 frames per second (FPS) using red, green, and blue (RGB) format
+   - 1280 × 960 at 12 FPS using RGB format
+   - 640 × 480 at 15 FPS using YUV (or raw YUV) format

The RGB format is a 32-bit format that uses a linear XR8R8G8B8 formatted color in a standard RGB color space. (Each component can vary from 0 to 255, inclusively.)

The YUV format is a 16-bit, gamma-corrected linear UYVY-formatted color bitmap. Using the YUV format is efficient because it uses only 16 bits per pixel, whereas RGB uses 32 bits per pixel, so the driver needs to allocate less buffer memory.

Because the sensor uses a USB connection to pass data to the PC, the bandwidth is limited. The Bayer color image data that the sensor returns at 1280 × 1024 is compressed and converted to RGB before transmission to the Kinect runtime. The runtime then decompresses the data before it passes the data to your application. The use of compression makes it possible to return color data at frame rates as high as 30 FPS, but the algorithm used for higher FPS rates leads to some loss of image fidelity.

# # Using the video stream

The video data can be used to give visual feedback to users so that they can see themselves interacting with the application, as shown in Figure 2-2. For example, you can add the detected skeleton or other information on top of the video to create an augmented reality experience, as you will see in Chapter 11, “Creating augmented reality with Kinect.”