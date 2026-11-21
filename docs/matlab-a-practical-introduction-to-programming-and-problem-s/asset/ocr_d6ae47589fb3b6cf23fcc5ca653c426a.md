```
>> rh = rectangle('Position', [0.2, 0.2, 0.5, 0.8],...
'Curvature', [0.5, 0.5]);
>> axis([0 1.2 0 1.2])
>> set(rh,'Linewidth',3,'LineStyle','-')
```

The patch function is used to create a patch graphics object, which is made from two-dimensional polygons. A simple patch in 2D space is defined by specifying the coordinates of three points as shown in Figure 11.23; in this case, the color red is specified for the polygon.

```
>> x = [0 0 0.5];
>> y = [0 0 1];
>> patch(x,y,'r')
```

Patches can also be defined in 3D space. A patch object is defined by both the vertices and the faces of the polygons that connect these vertices. One way of calling this function is patch(fv) where fv is a structure variable with fields called vertices and faces. For example, consider a patch that has four vertices in 3D space, given by the coordinates:

+   (1) (0, 0, 0)
+   (2) (1, 0, 0)
+   (3) (0, 1, 0)
+   (4) (0.5, 0.5, 1)

![](bbox=[0.5, 0.31, 0.9, 0.55])

![](bbox=[0.08, 0.58, 0.65, 0.92])