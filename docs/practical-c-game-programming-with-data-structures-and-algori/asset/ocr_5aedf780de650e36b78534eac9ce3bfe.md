![](bbox=[0.135, 0.095, 0.865, 0.165])

Figure 4.7 - Transition from time of the day

Now, if you run this demo like the result shown in Figure 4.7, do you notice what's wrong when you run the sample on your computer?

Yes – although we have achieved the desired day-night cycle, the color transitions are not smooth.

The problem occurs because we simply pick one single color from the table. However, these colors in the table don't provide a smooth transition from one to the next. We now understand it's not enough to just pick a single color from the table. We need to interpolate between the color of currentIdx and the color next to currentIdx to create a new color in between for a better color transition.

Now let's inherit the class ColorBlendingDemo and create a new class SmoothColorBlendingDemo in the following code snippet:

```
class SmoothColorBlendingDemo : public ColorBlendingDemo {
public:
    void Draw2D() override;
    SmoothColorBlendingDemo();
};
```

This new derived class in the above code will override the drawing function Draw2D() to implement a simple, smooth color transition:

```
void SmoothColorBlendingDemo::Draw2D()
{
    Vector2 position = { (float)(SCREEN_WIDTH - texture.width) / 2.0f,
                        (float)(SCREEN_HEIGHT - texture.height) / 2.0f };
    int nextIdx;
    Color c1 = dayToNightCycle[currentIdx];
    if (currentIdx < 31)
        nextIdx = currentIdx + 1;
    else
        nextIdx = 0;
    Color c2 = dayToNightCycle[nextIdx];
    float t = timeDiff / 0.5f;
```