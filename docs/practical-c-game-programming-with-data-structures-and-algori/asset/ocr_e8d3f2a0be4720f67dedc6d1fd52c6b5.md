To be able to make the color changes as smooth as possible, in the following code snippet of class ColorBlendingDemo, we create a table with 32 colors to represent the color changes from dawn to dusk:

```
static Color DayToNightCycle[32] = {
 // Morning (Dawn to Early Morning)
 {255, 240, 230, 255}, // Dawn (Light yellow-pink)
 {250, 220, 200, 255}, // Soft sunrise
 {240, 200, 170, 255}, // Early morning(warmer orange tones)
 //...
 {230, 240, 255, 255}//, // Soft blue sky (late morning)
 //{255, 255, 255, 255} // Midday again (completes the cycle)
 };
```

We would like to animate this cycle at a steady speed by reaching the next color value in the table in 0.5-second intervals. So, we can loop through day and night in around sixteen seconds. This is done in the Update() function:

```
void ColorBlendingDemo::Update(float elapsed)
{
 timeDiff += elapsed;
 if (timeDiff > 0.5f) {
 currentIdx++;
 timeDiff = 0.0f;
 }
 if (currentIdx >= 32)
 currentIdx = 32; // loop back to first color
}
```

We use the variable timeDiff to determine if we need to increase the value of currentIdx. This ensures the change of color isn't affected by the frame rate.

The drawing function in Draw2D() will take the current color to blend with the texture image:

```
DrawTexture(texture, position.x, position.y, dayToNightCycle[currentIdx]);
```

In the Draw2D() call of each frame, we take the color indicated by the array index of currentIdx to draw the scene. The scene will change its color every 0.5 seconds, as shown in Figure 4.7.