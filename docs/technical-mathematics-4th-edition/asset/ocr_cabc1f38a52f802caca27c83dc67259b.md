# EXAMPLE 16.62

Use complements to determine 9BD5.0216 - 75.70F16.

SOLUTION Since the minuend has two places to the right of the binary point and the subtrahend has three, we add a zero at the right of the minuend to make it 9BD5.02016. We add two zeros at the left of the subtrahend to make it 0075.70F16. These changes make the subtraction now read 9BD5.0216 - 0075.70F16.

The 15's complement of the subtrahend is FF8A.8F16, so its 16's complement is FF8A.8F16:

| Replace subtrahend with 16s complement | Add and drop the leading 1 |
| :--- | :--- |
| 9BD5.02016 + FF8A.8F16 | 9BD5.02016 + FF8A.8F16 |
| | 9B5F.91116 |

Dropping the leading 1, we see that 9BD5.0216 - 75.70F16 = 9B5F.91116.

# THE RGB COLOR MODEL

The standard color model used on the Internet is the RGB model. RGB stands for red, green, and blue. Each of these three colors is represented by a decimal value from 0 to 255 or the hexadecimal values 00 to FF. Each color is normally expressed in the form #RRGGBB, where RR, GG, and BB represent the hexadecimal digits for the amount of red, green, and blue. Zero indicates the absence of a particular color, and 255 (or the hex value FF) indicates the maximum use of that color.

# APPLICATION ELECTRONICS

# EXAMPLE 16.63

What are the RGB color representations for red, blue, and green?

SOLUTION The color red would use the maximum amount of red color and none of the colors green and blue. Thus, red is indicated by #FF0000. Blue uses the maximum amount of blue color and none of the colors red and green. Thus, blue is indicated by #0000FF. You would expect that green would use the maximum amount of green color and none of the colors red and blue. But, the color indicated by #00FF00 is called lime. Green is indicated by #008000.

# EXERCISE SET 16.6

In Exercises 1-8, determine each of the hexadecimal sums.

+   1. 50916 + 20116
+   2. B2A716 + 90316