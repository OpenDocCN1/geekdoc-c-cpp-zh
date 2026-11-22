# Rendering part of a region from the source texture

The next demo class, DrawPartialRotateDemo, demonstrates two more texture rendering features provided by Knight.

The first one is the ability to render part of the rectangle region inside the source texture. As in the Draw2D() function, we only render the dragon part of the original texture on the screen:

```
Rectangle sr = { 393, 6, 498-393, 431-6 };
Vector2 position = { (float)(SCREEN_WIDTH - sr.width) / 2.0f, (float)
(SCREEN_HEIGHT - sr.height) / 2.0f };
Vector2 origin = { 0.0f, 0 };
DrawTextureRec(texture, sr, position, WHITE);
```

The rectangle sr only includes a small region in the source texture. The position is the top-left corner of the cropped texture. The interesting part is the origin vector. It serves as the position of the pivot point inside the sub-texture.

![](bbox=[0.13, 0.43, 0.87, 0.69])

Figure 6 - Rendering only a partial rectangle region from the source texture

# Rotating the texture image

The second part is the ability to apply rotation to the texture:

```
position = { 300, 300 };
Rectangle dr = { position.x, position.y, fabs(sr.width), fabs(sr.height)
};
currentAngle += 40 * timeDiff;
```