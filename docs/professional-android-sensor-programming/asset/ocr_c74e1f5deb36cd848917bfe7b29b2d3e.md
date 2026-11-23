RgbAbsDiffGrayWb. When you build the image-processing pipeline you'll retain a reference to the RgbAbsDiffGrayWb so you can set the white balance value before processing:

```
mRgbd = new RgbaAbsDiffGrayWb(Color.GREEN);
gbr = new GrayReduce(2, 2);
Gray8Threshold gbt = new Gray8Threshold(-96, true);
mSeqThreshold = new Sequence(mRgbd);
mSeqThreshold.add(gbr);
mSeqThreshold.add(new GrayHistEq());
mSeqThreshold.add(gbt);
```

You push the input RgbImage to mFxp, an object of type FindBrightestPoint, to get the white-balance color. Then you set the white-balance color before processing by calling the setWhiteBalance() method of mRgbd:

```
mFxp.push(rgb);
int nBrightestColor = mFxp.getBrightestColor();
mRgbd.setWhiteBalance(nBrightestColor);
...
mSeqThreshold.push(rgb);
```

To use the white-balance color you'll compensate for the color of the illumination by modifying the color of each RGB pixel so it has the color it would have if the illumination were white. Figure 13-7 shows an example. Suppose the illumination was tinted orange, the way it would be under incandescent light. Then the white balance RGB color might be, for example (255, 228, 190). Under this light, a green object the color of the Android logo, which has the official RGB color (164, 198, 57), would tend to have its green, and especially its blue, color muted. The effect of light color on a surface is multiplicative. So, the Android logo might have the RGB color (168, 146, 42), as shown in Figure 13-7. The Android logo is no longer green, but more of an olive brown.

![](bbox=[0.08, 0.61, 0.45, 0.84])

# FIGURE 13-7: Effect of light on the Android logo