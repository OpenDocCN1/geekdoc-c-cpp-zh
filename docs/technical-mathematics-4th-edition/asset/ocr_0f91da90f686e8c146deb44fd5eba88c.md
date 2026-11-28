# APPLICATION MECHANICAL

# EXAMPLE 9.49

![](bbox=[0.08, 0.195, 0.26, 0.3])

Figure 9.7

The length of a rectangular piece of cardboard is 4 in. more than its width. A 3-in. square is removed from each corner as shown in Figure 9.7. The remaining cardboard is bent to form an open box. If the volume of the box is 420 in³, what are the dimensions of the original piece of cardboard?

SOLUTION We will begin by letting x be the width, in inches, of the original piece of cardboard. The length of this cardboard is x + 4 in. After the squares are removed and the sides have been folded up, the dimensions of the box are

```
length = (x + 4) - 2 · 3 = x - 2
width = x - 6
height = 3
```

The volume, 420 in.³, is: length × width × height, or V = lwh, and so we obtain

```
(x - 2)(x - 6)3 = 420
(x - 2)(x - 6) = 140
x² - 8x + 12 = 140
x² - 8x - 128 = 0
(x - 16)(x + 8) = 0
x = 16 or x = -8
```

It would make no sense for the width of a piece of cardboard to be -8 in., so we reject x = -8 as an answer.

Thus, the piece of cardboard must have a width of 16 in. and a length of 16 + 4 = 20 in.

# APPLICATION GENERAL TECHNOLOGY

# EXAMPLE 9.50

A ball is thrown upward from the top of a building that is 555 ft high with an initial velocity of 64 ft/s. The height of the ball in feet above the ground at any time t is given by the formula s(t) = 555 + 64t - 16t². When will the ball hit the ground?

SOLUTION When the ball hits the ground, its height will be 0. So, we want to solve the equation

```
0 = 555 + 64t - 16t²
```

for t. First write the equation in standard form and then use the quadratic formula to solve it. Multiplying the equation by -1 produces

```
16t² - 64t - 555 = 0
```