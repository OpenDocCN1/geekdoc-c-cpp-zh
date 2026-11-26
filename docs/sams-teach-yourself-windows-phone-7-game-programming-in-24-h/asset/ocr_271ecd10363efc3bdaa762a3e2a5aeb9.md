This concept is powerful in terms of gameplay! Let's say you do know the angle and use it to calculate velocity, then send a bullet on its way, as we did in the preceding example. Okay, that's great. But what if you wanted to slow down that sprite, make it stop, and even begin moving in reverse? Not in terms of a bullet, but any sprite, like a spaceship or a car? We can do these things.

> This code could be used to cause one sprite to continually point at another sprite. Instead of using a target screen coordinate, use the location of a moving target sprite instead!

The secret behind all this advanced velocity code is another trig function called arctangent. Arctangent is an inverse trigonometric function—specifically, the inverse of tangent, which itself is opposite over adjacent (side divided by side b), as shown in Figure 9.4. Since I don't want to get into deriving these trig functions, let's just jump to the function name in XNA. There are two versions: Math.Atan(), which takes one parameter, and Math.Atan2(), which takes two parameters (double y, double x). This math function returns the angle whose tangent is the quotient of two specified numbers.

![](bbox=[0.25, 0.5, 0.65, 0.85])

FIGURE 9.4 A right triangle is the basis for trigonometry. Illustration courtesy of Wikipedia.