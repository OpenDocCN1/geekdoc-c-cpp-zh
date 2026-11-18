![](bbox=[0.31, 0.12, 0.72, 0.25])

# FIGURE 7.5 Writing model.

| s | d | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| 0 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 1 | 1 | 1 | 1 |
| 1 | 0 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 | 0 | 0 | 1 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 | 0 | 1 |

# FIGURE 7.6 Writing modes.

denote a writing mode; equivalently, we can denote writing modes by the logical operation defined by the column. Suppose that we think of the logical value "1" as corresponding to a background color (say, white) and "0" as corresponding to a foreground color (say, black). We can examine the effects of various choices of f. Writing modes 0 and 15 are clear operations that change the value of the destination to either the foreground or the background color. The new value of the destination bit is independent of both the source and the destination values. Modes 3 and 7 are the normal writing modes. Mode 3 is the function

```
$d \leftarrow s$.
```

It simply replaces the value of the destination bit with the source. Mode 7 is the logical OR operation:

```
$d \leftarrow s + d$.
```

Figure 7.7 shows that these two writing modes can have different effects on the contents of the frame buffer. In this example, we write a dashed line into a frame buffer that already had a black (foreground colored) rectangle rendered into it. Both modes write the foreground color over the background color, but they differ if we try to write the background color over the foreground color. Which mode should be used depends on what effect the application programmer wishes to create.