```
kernel void lensEffect(global uchar4 *inputbuffer, global uchar4 *buffer,
               int width, int height, int mouse_x,
               int mouse_y) {
    float 1, w;
    float2 delta, src_p, dst_p, mouse_p;
    uchar4 color;
    int2 global_id = { get_global_id(0), get_global_id(1) };
    // conversion int -> float
    dst_p.x = global_id.x;
    dst_p.y = global_id.y;
    mouse_p.x = mouse_x;
    mouse_p.y = mouse_y;
    mouse_p.y = mouse_y;
    delta = mouse_p - dst_p;
    l = length(delta);
    if (l < EFFECTSIZE) {
        w = EFFECTSIZE - l;
        src_p = mouse_p - delta * 0.3 * pow(EFFECTSIZE / w, 0.1);
    } else {
        src_p = dst_p;
    }
    // getting the appropriate pixel from input and copy it's value to output
    color = getpixel(inputbuffer, width, height, (int)src_p.x, (int)src_p.y);
    setpixel(buffer, width, height, global_id.x, global_id.y, color);
}
```

# Listing 3.87: OpenCL kernel producing lens effect.

![](bbox=[0.27, 0.51, 0.73, 0.76])

# Figure 3.18: Graphical description of the method used by kernel to generate lens effect.

pixel is at the coordinates equal to the global ID, so every kernel instance calculates the pixel at its own coordinates. The center of the lens effect is called mouse_p and the destination pixel coordinates are called dst_p. The value that must be calculated is src_p. Note that at some distance from center, the effect is not present.