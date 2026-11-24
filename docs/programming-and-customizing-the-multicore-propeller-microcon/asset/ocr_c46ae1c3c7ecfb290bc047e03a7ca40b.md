![](bbox=[0.08, 0.1, 0.92, 0.63])

**Figure 7-5** Picture imaged by the PropCVCapture object.

The program uses the Conduit object to stream the video to ViewPort, where I can watch the camera's output, look at horizontal and vertical scan lines, and measure the value of individual pixels. See Fig. 7-5 for our first picture of the world!

```
CON
_clkmode = xtal1 + pll16x
_xinfreq = 5_000_000
OBJ
vp : "Conduit" 'Transfers data to/from PC
video : "PropCVCapture" 'Capture video signal
pub watchTV|videoFrame[6000],a,blob
vp.register(video.start(@videoFrame,video@HVIDEO0))
vp.config(string("start:video"))
vp.share(@blob,@blob)
repeat
```