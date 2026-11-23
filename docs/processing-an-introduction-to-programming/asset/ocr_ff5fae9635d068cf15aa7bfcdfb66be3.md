We see this result because the first four arguments,

```
`arc(50, 60, 90, 75, radians(90), radians(180));`
```

define an ellipse,

![](bbox=[0.41, 0.2, 0.59, 0.35])

and the last two arguments,

```
`arc(50, 60, 90, 75, radians(90), radians(180));`
```

specify that we want only the portion of this ellipse that is between the 90° position and the 180° position to be drawn:

![](bbox=[0.37, 0.49, 0.62, 0.64])

We can also describe the angles using negative degrees

![](bbox=[0.3, 0.69, 0.7, 0.87])

as long as the start angle and end angle describe a clockwise rotation. For example, the following call to the arc() function,