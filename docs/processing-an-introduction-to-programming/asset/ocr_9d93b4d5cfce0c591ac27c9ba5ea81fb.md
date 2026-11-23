![](bbox=[0.44, 0.09, 0.63, 0.29])

The seventh and eighth arguments we supply to the quad() function

```
quad( 0, 0, 0, 60, 90, 75, 110, 35 );
```

specify the column and row, respectively, of the pixel location for the fourth vertex of the quadrilateral:

![](bbox=[0.44, 0.44, 0.63, 0.63])

In summary, the basic form of the quad() function is

```
quad( column₁, row₁, column₂, row₂, column₃, row₃, column₄, row₄ );
```

The parameters are

+   - column₁ The pixel column location of the first vertex
+   - row₁ The pixel row location of the first vertex
+   - column₂ The pixel column location of the second vertex
+   - row₂ The pixel row location of the second vertex
+   - column₃ The pixel column location of the third vertex
+   - row₃ The pixel row location of the third vertex
+   - column₄ The pixel column location of the fourth vertex
+   - row₄ The pixel row location of the fourth vertex