# # SECTION 03 | MANAGING N-GONS

![](bbox=[0.05, 0.15, 0.48, 0.32])

# ## REMOVING N-GONS WITH 6 SIDES | 03

This is another useful technique for managing 6-gons.

+   **Step 01:** Locate the n-gon.

+   **Step 02:** Create two new edges splitting the n-gon into two tris and a quad using Polygon Split or Edge Slice. Then use one of the techniques you learned in Section 02 to manage the triangles and have an all-quad mesh.

![](bbox=[0.05, 0.34, 0.48, 0.51])

# ## REMOVING N-GONS WITH 6 SIDES | 04

This technique introduces a new tool for managing 6-gons.

+   **Step 01:** Locate the n-gon.

+   **Step 02:** Select the n-gon.

+   **Step 03:** Use the Spiky Tool to create new edges connected to a new vert in the center of the n-gon.

The Spiky Tool is a polygon tool that takes selected polygons, adds a vertex to the center of the polygon and creates new edges connecting all the verts of the polygon to the center vert.

![](bbox=[0.05, 0.52, 0.48, 0.73])

If your software doesn't have a tool like the Spiky tool, use the bevel and collapse technique covered in Removing Two Triangles | 02.

+   **Step 04:** Select the edges in the center shaped like an X.

+   **Step 05:** Delete/Remove the selected edges.

![](bbox=[0.05, 0.75, 0.25, 0.88])

With these steps completed, the n-gon is converted into two quads.

# ## PRACTICE WHAT YOU'VE LEARNED

You now have more ways to tackle a 6-gon. Practice what you've learned to commit it to memory.

Once you are finished, return to the guide and continue to the next lesson.

![](bbox=[0.05, 0.85, 0.25, 1.0])