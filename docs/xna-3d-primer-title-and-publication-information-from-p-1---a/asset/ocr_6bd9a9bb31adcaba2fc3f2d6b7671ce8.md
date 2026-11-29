# Model Loading Gotchas

Getting a model to load and render properly in XNA may seem simple but can quickly become a nightmare. Here are a few tips for debugging models:

+   - Set the BasicEffect.EmissiveColor to White — By default, the emissive color (the color reflected by the object) is black, and this can hide textures.
+   - Triangulate the Model Before Importing in XNA — All 3D graphics become triangles at some point on the way to the monitor, yet most 3D modeling tools store complex polygons to save space, leaving XNA to calculate the triangles which can result in “holes” in the model. It’s best to use the triangulate feature in the 3D modeling tool to ensure that the full triangles are in the model data.
+   - Set GraphicsDevice.RenderState.FillMode — This property can be set to WireFrame causing the 3D object to be rendered as a wireframe only and is useful when tracking down errors in a model.
+   - Set Model Textures to Build None — By default, when adding an image to the Content project, a build type of Compile is set on the file, resulting in duplicate processing of the same file. Save build time and space by changing this to None for images that are referenced by a model.

# Collision Detection

Collision detection is the process of determining if two objects intersect. In two dimensions, this involves checking to see if one sprite shares the same pixels as another; in three dimensions, however, things are a bit more complex.

The easiest and most common method for 3D collision detection is done using spheres. Each 3D object is assigned a sphere that wraps the object. Collisions are tested for by calculating the distance between two spheres, and a collision is true if this distance is less than the sum of the radius of both spheres.

To represent a sphere, only two pieces of information are needed — a point for the location and a measure of the radius. XNA provides a BoundingSphere structure that has a Vector3 for the position and a float for the radius. BoundingSphere provides two methods to aid in collision detection — BoundingSphere.Intersects, which tests just for intersection; and BoundingSphere.Contains, which will return an enumeration if the second object intersects the sphere, is contained by the sphere, or is disjointed (having no overlap between the two objects).

In the following code, I take the diamond VertexPositionColor Array from previous examples and create a BoundingSphere for collision detection.

```
diamondSphere = BoundingSphere.CreateFromPoints(
    from v in diamond select v.Position);
diamondSphere.Center = diamondPosition;
diamondSphere.Radius *= diamondScale;
```