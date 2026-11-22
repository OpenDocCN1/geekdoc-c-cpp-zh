# FIGURE 5.24
Trace of the Moving Ball

![](bbox=[0.28, 0.11, 0.92, 0.5])

# EXERCISES FOR SECTION 5.11

# Self-Check

1. What would be drawn by the following fragment?

```
radius = 20;
x = radius;
y = getmaxy() / 2;
for (int i = 1; i <= 10; ++i)
{
    color = i & 16;
}
```

# TABLE 5.7 Functions in Graphics Library

| Function Prototype | Effect |
| :--- | :--- |
| void clearviewport() | Clears the active viewport. The current window is the default viewport. |
| void delay(int) | The program pauses for the number of milliseconds specified by its argument. |
| swapbuffers() | Swaps the buffers if double buffering is turned on. |