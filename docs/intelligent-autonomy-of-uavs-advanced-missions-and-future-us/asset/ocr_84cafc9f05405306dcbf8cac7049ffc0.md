is a square or a rectangle with more columns than rows, and counter-clockwise when the area is a rectangle with more rows than columns. These initial selections are defined in this way in order to reduce the number of turns.

+   3. The pattern direction is defined as the sense of movement where the path gets closer to the area limits. This ensures that each loop of the spiral is closer to the boundary than the previous one. If the motion is in other directions, the distance to the area limits will not change. The distance between the path and the boundary only decreases when the robot is moving in the pattern direction.

For example, in [5] the problem of locating a UGV using a UAV is considered, maximizing the probability of finding the ground vehicle. The length of the spiral between the UAV and ground vehicle at time \( T=0 \) is an important parameter. Knowing the description of the spiral \( r = m\theta \), its length \( L \) is given by:

```
\( L = \frac{m}{2} \theta_{max} \sqrt{1 + \theta_{max}^2} + \frac{1}{2} \ln \left[ \theta_{max} + \sqrt{1 + \theta_{max}^2} \right] \) (3.39)
```

With this equation and the UAV's average speed \( V_a \), it is possible to determine the time for the UAV to navigate to the start point of the ground vehicle:

```
\( t = \frac{L}{V_a} \) (3.40)
```

The location of the ground vehicle after the elapsed time needs to be predicted. One method for mapping the possible location includes describing circles with radius \( r \):

```
\( r = V_g t \) (3.41)
```

The focal length \( f \) can be determined as follows:

```
\( f = \frac{ccd_y / 2}{\tan(\pi / 7)} \) (3.42)
```

The angle of view of the camera can be defined as:

```
\( aov_x = 2 \arctan ccd_x / (2f) \\
 aov_y = 2 \arctan ccd_y / (2f) \) (3.43)
```

Now, the field of view can be described as:

```
\( fov_x = h \tan aov_x \\
 fov_y = h \tan aov_y \) (3.44)
```

The maximizing factor to determine is the height of the UAV:

```
\( h = \max \left( \frac{fov_x}{\tan(aov_x)}, \frac{fov_y}{\tan(aov_y)} \right) \) (3.45)
```

Maximizing the probability of capturing the ground vehicle implies that the field of view must be greater or equal to the circular area describing the possible location of the ground vehicle.