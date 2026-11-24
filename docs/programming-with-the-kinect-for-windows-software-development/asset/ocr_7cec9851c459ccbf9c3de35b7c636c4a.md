```
break;
case 6:
    depthFrame32[32 + 1] = intensity;
    depthFrame32[32 + 2] = intensity;
    break;
case 7:
    depthFrame32[32] = intensity;
    depthFrame32[32 + 1] = intensity;
    depthFrame32[32 + 2] = intensity;
    break;
        }
    }
}
```

The main method here is ConvertDepthFrame, where the potential user ID and the depth value (expressed in millimeters) are extracted:

```
int user = depthFrame616[i6] & 0x07;
int realDepth = (depthFrame616[i6] >> 3);
byte intensity = (byte)(255 - (255 * realDepth / 0x1fff));
```

As mentioned in Chapter 2, you simply have to use some bitwise operations to get the information you need out of the pixel. The user index is on the three low-order bits, so a simple mask with 00000111 in binary form or 0x07 in hexadecimal form can extract the value. To get the depth value, you can remove the first three bits by offsetting the pixel to the right with the >> operator.

The intensity is computed by computing a ratio between the maximum depth value and the current depth value. The ratio is then used to get a value between 0 and 255 because color components are expressed using bytes.

The following part of the method generates a grayscale pixel (with the intensity related to the depth), as shown in Figure 3-2. It uses a specific color if a user is detected, as shown in Figure 3-3. (The blue color shown in Figure 3-3 appears as gray to readers of the print book.)