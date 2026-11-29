# SECTION 02 | MANAGING TRIANGLES

![](bbox=[0.061, 0.125, 0.476, 0.339])

![](bbox=[0.061, 0.348, 0.476, 0.563])

![](bbox=[0.061, 0.572, 0.476, 0.786])

# REMOVING A SINGLE TRIANGLE | 02

**Step 01:** Locate the triangle.

**Step 02:** Select the edges shown in the image. Use ring selection to speed up the selection process.

**Ring Selection** enables you to select a single edge, and this selection can be automatically expanded to include all edges adjacent to the selection across quads. Ring selection will select all the vertical edges at the same “latitude” within a polygon loop. This powerful selection option is the counterpart to loop selection, which will select all the vertical edges with the same “longitude.”

If your software doesn’t include a ring selection option, simply select the edges manually.

**Step 03:** Collapse the selected edges using the **Collapse Edge** command.

The **Collapse Edge** command removes the selected edges without destroying the integrity of the geometry. Any selected edge is deleted but no hole is left behind. Instead, the mesh heals, closing any gaps by merging the neighboring elements together.

If your software doesn’t include a collapse edge command, an alternative method is to simply join/merge the top vert to the bottom vert for each edge selected. While this involves additional steps, it will produce the desired results.

With the edges collapsed, the offending triangle is removed, and an all-quad mesh is created.

![](bbox=[0.065, 0.727, 0.224, 0.982])

# PRACTICE WHAT YOU'VE LEARNED

Time for more hands-on practice. You now have two options for removing the triangle. The more techniques you obtain, the more solutions you have when faced with a problem.

Once you are finished, return to the guide and continue to the next lesson.