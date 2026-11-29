# SECTION 04 | SPINNING EDGES

![](bbox=[0.06, 0.11, 0.26, 0.28])

![](bbox=[0.28, 0.11, 0.48, 0.28])

![](bbox=[0.06, 0.29, 0.26, 0.45])

![](bbox=[0.28, 0.29, 0.48, 0.45])

![](bbox=[0.06, 0.46, 0.26, 0.62])

![](bbox=[0.28, 0.46, 0.48, 0.62])

![](bbox=[0.06, 0.63, 0.26, 0.79])

# SPINNING EDGES | 03

In the *Removing N-Gons with 7 Sides | 01* exercise, we converted a 7-gon into two quads and a triangle. Of course there are many techniques to manage the remaining tri, but let's take a look at an alternative solution now that we have the power of spinning edges in our modeling arsenal.

**Step 01**: Locate the triangle you'd like to manage.

**Step 02**: Select the edge on the right side of the triangle.

**Step 03**: Use the *Spin Edge* tool to rotate the edge.

**Step 04**: Spin the selected edge again.

**Step 05**: Spin the selected edge one more time.

Take note that after three spins, the configuration didn't return to its original configuration. This is because the edge we spun was connected to a triangle and a quad, so the three spin rule doesn't apply.

**Step 06**: Select the edges that make up the edge ring shown in the image.

**Step 07**: Collapse the selected edges to create an all-quad mesh.

In this example, the triangle was relocated before being removed. I often refer to this as "chasing." It's just another way of saying "moving." I could have simply collapsed edges where the triangle was originally located, but I wanted to showcase this handy technique for moving components of your topology by simply spinning edges.

![](bbox=[0.06, 0.75, 0.22, 0.98])

# PRACTICE WHAT YOU'VE LEARNED

I intentionally showed each spin in the steps above instead of just having you spin the edge three times. I want you to study the configurations that are created and store them into memory for future use. Knowing the outcome of a spin before it happens will make you a more efficient modeler. Practice this technique until you feel confident with it. Once you are finished, return to the guide and continue to the next lesson.