![](bbox=[0.05, 0.13, 0.4, 0.33])

the vector formed by point subtraction between the eyepoint and the at point,

```
vpn = a - e,
```

and normalizing it,

```
n = vpn / |vpn|.
```

The view-reference point is the eye point. Hence, we need only to add the desired up direction for the camera, and a function to construct the desired matrix LookAt could be of the form³

```
mat4 LookAt(point4 eye, point4 at, vec4 up)
```

or the equivalent form

```
mat4 LookAt(GLfloat eyex, GLfloat eyey, GLfloat eyez,
GLfloat atx, GLfloat aty, GLfloat atz,
GLfloat upx, GLfloat upy, GLfloat upz);
```

Note that once we have computed the vector vpn, we can proceed as we did with forming the transformation in the previous section. A slightly simpler computation would be to form a vector perpendicular to n and v_up by taking their cross product and normalizing it,

```
u = (v_up x n) / |v_up x n|.
```