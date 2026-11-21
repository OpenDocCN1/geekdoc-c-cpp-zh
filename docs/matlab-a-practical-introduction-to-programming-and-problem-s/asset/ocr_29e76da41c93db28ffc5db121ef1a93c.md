![](bbox=[0.21, 0.12, 0.63, 0.39])

# **FIGURE 14.9** Image from a JPEG file displayed using image

The image can be changed by manipulating the numbers in the matrix. For example, multiplying every number by 0.75 will result in a range of values from 0 to 191 instead of 0 to 255. Since the larger numbers are brighter, this has the effect of dimming the hues in the pixels, as shown in Figure 14.10.

```
>> dimmer = 0.75*myimage1;
>> image(dimmer)
```

![](bbox=[0.21, 0.64, 0.63, 0.91])

# **FIGURE 14.10** Image dimmed by manipulating the matrix