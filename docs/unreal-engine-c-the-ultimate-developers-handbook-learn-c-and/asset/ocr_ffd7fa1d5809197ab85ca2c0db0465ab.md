coordinates in 3D space. The rotation of an object determines its orientation in the world. The scale of an object determines its size with respect to the X, Y and Z axes in space. More will be explained in this chapter on coordinate systems in the section titled Coordinate Systems and Vectors .

If the selected object has a Static Mesh , it will show up here in the Details panel. A Static Mesh is a piece of geometry. Static Meshes are different than skeletal meshes, which have skeleton information that is used to morph the mesh for animations. Static Meshes do not have skeleton information and cannot be morphed for animations, hence the term “static.”

Any materials associated with the meshes on the selected object will also appear in the Details panel.

Meshes, materials, and other items that appear in the Details panel have a dropdown which allows you to change the asset used for that item. If the dropdown is grayed out, you may not change the asset assigned to that item. If it is not grayed out, you may change the asset. Under the dropdown are icons: an arrow, a magnifying glass, and, if the item is populated with a value, a bent yellow arrow.

![](bbox=[0.38, 0.545, 0.62, 0.595])

# Figure 1.8: The Arrow, Magnifying Glass, and Bent Yellow Arrow Icons

Note: this bent arrow will only be present if a property has been changed from default. The left-most arrow, when hovered, pops up a tool-tip that says “Use Selected Asset from Content Browser .” If you click this while you have an asset selected in the Content Browser , that selected asset will be used to replace the asset assigned to this item in the Details panel. This will only occur if the item selected in the Content Browser is compatible with the type of asset for this item. The magnifying glass has a tool-tip that says “Browse to ‘Asset_Name’ in Content Browser.” Clicking this will open the file location of that asset in the Content Browser . The tool-tip for the bent arrow says “Reset to Default Static Mesh: None” in the case of a Static Mesh item. Clicking