# Exporting Graphics for 3D Printing

The previous section shows useful methods for exporting files that can be used in other software environments. 3D printing is also becoming a popular avenue for visualization since it produces a physical object that can be held and examined with a tactile approach.While the **Export** command accepts file formats that are suitable for use with a 3D printer, Mathematica also contains functions specifically designed to create 3D output by eliminating potential errors related to the printing process.

Similar to the built-in datasets for 2D images, Mathematica includes sample datasets for 3D images. These datasets can be discovered by evaluating an appropriate function call to **ExampleData**.

```
ExampleData["Geometry3D"]
```

```
{{Geometry3D, BassGuitar}, {Geometry3D, Beethoven}, {Geometry3D, CastleWall}, {Geometry3D, Cone}, {Geometry3D, Cow}, {Geometry3D, Deimos}, {Geometry3D, Galleon}, {Geometry3D, HammerheadShark}, {Geometry3D, Horse}, {Geometry3D, KleinBottle}, {Geometry3D, MoebiusStrip}, {Geometry3D, Phobos}, {Geometry3D, PottedPlant}, {Geometry3D, Seashell}, {Geometry3D, SedanCar}, {Geometry3D, SpaceShuttle}, {Geometry3D, StanfordBunny}, {Geometry3D, Torus}, {Geometry3D, Tree}, {Geometry3D, Triceratops}, {Geometry3D, Tugboat}, {Geometry3D, UtahTeapot}, {Geometry3D, UtahWVBug}, {Geometry3D, Vase}, {Geometry3D, VikingLander}, {Geometry3D, Wrench}, {Geometry3D, Zeppelin}}
```

Any of these example models can be passed to the **ExampleData** function to display a 3D rendering of the object. The following input returns a 3D model of a zeppelin, which is stored in a variable named **zeppelinModel**.

```
zeppelinModel = ExampleData[{"Geometry3D", "Zeppelin"}]
```

![](bbox=[0.186, 0.712, 0.606, 0.843])