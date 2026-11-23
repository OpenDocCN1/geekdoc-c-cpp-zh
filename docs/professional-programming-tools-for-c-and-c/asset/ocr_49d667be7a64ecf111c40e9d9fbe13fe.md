```
int pixel_idx = n_channels * ( y * width + x );
```

For an RGB image this gives us the index of that pixel's red channel. To get the green channel byte's index add +1, and +2 for blue.

To set the colour of a pixel:

```
image_ptr[ pixel_idx + 0 ] = 0xFF; // red channel
image_ptr[ pixel_idx + 1 ] = 0x00; // green channel
image_ptr[ pixel_idx + 2 ] = 0x7F; // blue channel
```

I've used hexadecimal numbers here for convenience, but you can also use the decimal numbers. Just remember that each channel is only one byte, so only decimal values 0-255 (00-FF in hexadecimal) are valid. You may have just had an "Aha!" moment thinking about how HTML colours are expressed?

With this knowledge we can draw into the image we keep in memory, at any pixel we wish. You might find it convenient to write a function similar to:

```
draw_pixel( uint8_t* image_ptr, int x, int y, uint8_t r, uint8_t g, uint8_t_t b )
```

Or you can loop over image memory to fill regions

```
for ( int y = 0; y < height; y++ ) {
    for ( int x = 0; x < width / 2; x++ ) {
        int pixel_idx = n_channels * ( y * width + x );
        image_ptr[pixel_idx + 0 ] = 255;
        image_ptr[pixel_idx + 2 ] = 255;
    }
}
```