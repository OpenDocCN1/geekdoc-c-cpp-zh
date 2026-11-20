The inner loop assembles a row of pixels in the image in memDC, using the SetPixel() API function to set each pixel to a color determined by the value returned by the IteratePoint() function. The arguments to SetPixel() are the DC, the x and y coordinates of the pixel to be set, and the color.

The memDC context is reused for each row of pixels in the client area, so before starting the next row, you write the contents of memDC to the client area DC, hdc, using the BitBlt() function (Bit Block Transfer). The arguments to this function are the destination DC (hdc); the coordinate of the first pixel; the number of pixels in a row (imageWidth) and the number of rows (1); the source DC (memDC); the x and y coordinates of the first pixel is the source DC (0,0); and a raster operation code (SRCCOPY) that determines how the source pixels are to be combined with the destination.

Finally, after the nested loops finish executing, you delete the bitmap and the DC resource you created, and release the DC you obtained from Windows, because they are no longer required.

The last bit of code you need to add is in the WndProc() function:

```
case WM_PAINT:
    hdc = BeginPaint(hWnd, &ps);
    // TODO: Add any drawing code here...
    DrawSet(hWnd);
    EndPaint(hWnd, &ps);
    break;
```

You just need to add the call to DrawSet() as the action for a WM_PAINT message.

When you compile and execute the example, you should get the window shown in Figure 13-2.

![](bbox=[0.07, 0.55, 0.72, 0.92])

FIGURE 13-2