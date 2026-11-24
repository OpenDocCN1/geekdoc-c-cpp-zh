# The OpenCV frame analysis

The OpenCV frame thread is looking at each new video frame coming from the camera and performing analysis on the images in the video frame looking for that pesky blue ball:

```
for frame in camera.capture_continuous(rawCapture, format="bgr",
    use_video_port=True):
    image = frame.array
    cv2.line(image, (300, 240), (340, 240), (128, 255, 128), 1)
    cv2.line(image, (320, 220), (320, 260), (128, 255, 128), 1)

if True:
    hsv = cv2.cvtColor(image, cv2.COLOR_BGR2HSV)
    mask = cv2.inRange(hsv, colorLower, colorUpper)
    mask = cv2.erode(mask, None, iterations=2)
    mask = cv2.dilate(mask, None, iterations=2)
    cv2.imshow("OpenCV Mask", mask)

cnts = cv2.findContours(mask.copy(), cv2.RETR_EXTERNAL,
    cv2.CHAIN_APPROX_SIMPLE)[-2]
```

The for loop reads the frame from the Pi camera. Note that as long as the camera is running, the loop never ends. The cv2.line statements first draws a crosshair on the frame. This process is called overlaying, and you use it several times in this thread to put text and information on the screen (see Figure 4-8) as well as a bounding box on the target (the ball, we hope).

![](bbox=[0.25, 0.57, 0.74, 0.89])

FIGURE 4-8: The OpenCV processed frame.