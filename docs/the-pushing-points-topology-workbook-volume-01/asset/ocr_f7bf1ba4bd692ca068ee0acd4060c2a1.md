# # SECTION 06 | EXPLORING BEVELS

# ## EXPLORING BEVELS | 11

Adding holes in meshes is a common task. There are countless ways to tackle this type of topology, but since we haven't really beveled any verts, let's look at a technique that requires us to do so.

+   - Step 01: Start with a gridded mesh.
+   - Step 02: Select a vert in the center of four quads.
+   - Step 03: Bevel the vertex using the Vertex Bevel tool.
+   - Step 04: Cut in four edges using the Edge Slice tool to convert the four n-gons into quads.
+   - Step 05: Select the remaining n-gon.
+   - Step 06: Delete/Remove the selected poly.
+   - Step 07: Select the boundary edges of the hole.
+   - Step 08: Use the Radial Align tool to reshape the selection into a perfect circle.

The Radial Align tool moves the verts positions in your selection along a circle or polygon.

If you don't have Radial Align or something similar to work with, manually edit the shape by adjusting the placement of the verts that make up the hole geometry.

![](bbox=[0.06, 0.13, 0.48, 0.77])

# ## PRACTICE WHAT YOU'VE LEARNED

Here is your chance to practice beveling verts. Give it a go and start making some holes.

Once you are finished, return to the guide and continue to the next lesson.