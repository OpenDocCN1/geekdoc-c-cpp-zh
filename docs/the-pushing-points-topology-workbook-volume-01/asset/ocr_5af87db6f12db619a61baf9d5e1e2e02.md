# SECTION 02 | MANAGING TRIANGLES

![](bbox=[0.05, 0.13, 0.49, 0.62])

# REMOVING TWO TRIANGLES | 11

This solution for solving triangle pair topology is extremely useful and one that I use often.

**Step 01:** Locate the triangle polygons.

**Step 02:** Select the quad polygons that separate the triangles.

**Step 03:** Convert the selected polygons into triangles using the **Triple** command.

The **Triple command** subdivides any selected polygon with more than 3 vertices so that it consists only of triangle polygons. This can be very useful for quickly breaking an n-gon down into triangles.

If your software doesn't have the **Triple** command, manually split each quad into triangles.

I know it looks like we are heading in the wrong direction by creating additional triangles but trust me, this will work out in the end.

Note: If you need to change the configuration of an edge that separates two triangles, remove the offending edge and manually split the polygon. We'll be looking at a more efficient process using the **Spin Edge** command in **Section 04** of the book.

**Step 04:** Select the edges that separate the triangle pairs.

**Step 05:** Delete/Remove the selected edges.

With these steps completed, the offending triangles are converted into quads, and an all-quad mesh is created.

# PRACTICE WHAT YOU'VE LEARNED

This is a new technique, so be sure to spend some extra time with this one. Pay close attention to the edges you are removing to ensure you create an all-quad mesh.

Once you are finished, return to the guide and continue to the next lesson.