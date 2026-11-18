# ## New Video Attributes

Several new attributes are available for the video element. In the earlier examples, you used the width and height attributes, which are not required, but we recommend setting these values because it helps with loading time. Setting these will stretch or skew your video because the video element puts the video in the middle of the box, so if you set the height and width to be 200 by 1000, then the browser will shrink down the video accordingly and keep it in proportion.

# ### The src Attribute

Listing 7.1 at the start of the chapter shows a very basic example of the video element, and it contains a src attribute. But using src means you are limited to one video file, and because the codec and browser issues, this makes it pretty useless for the time being. Instead of using src, consider choosing the source element within video, as used in Listing 7.4, so you can then make the video work across the browsers.

# ### The poster Attribute

The poster attribute is used to display a single image in place of the video while the video is downloading or just waiting to be started. The poster image is intended to give the viewer an idea of what the video is like or what it is about. The image can be a .gif, .jpg, or .png file (although transparent PNGs will not overlay the video). If there is no poster, then the browser just shows the first frame of the video, which may be suitable for your needs. If not, here is how to set the poster image, and Figure 7.1 shows how it looks on page load.

```
<video width="640" height="480" poster="poster.gif">
```

![](bbox=[0.3, 0.58, 0.75, 0.86])

Figure 7.1 A poster image displayed in Google Chrome