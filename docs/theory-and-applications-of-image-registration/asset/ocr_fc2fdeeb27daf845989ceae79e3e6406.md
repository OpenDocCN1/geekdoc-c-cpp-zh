![](bbox=[0.108, 0.111, 0.85, 0.333])

Figure 10.6 Feature-based matching.

A matching algorithm usually includes the following three steps:

+   1. **Extract features in the given image pair:** For example, if the matching primitives are line segments, an edge detector such as the Canny edge detector is used to detect the edges. Then, line segments are formed by a line tracking and fitting approach or by the Hough transform. A line segment can be defined by its endpoints, length, orientation, and average contrast.
+   2. **Define similarity measure:** If the features are line segments, the similarity between two line segments in the images can be formulated in terms of differences in orientations, lengths, and contrasts of the lines.
+   3. **Search correspondences:** We expect that only a few candidates for a primitive in image (a) will be within the search range in image (b). The candidate with the highest similarity value is taken as the correspondence.

For each primitive in image (a), a search is made in image (b) for its correspondence. The motion vector (d_x, d_y) is then set to the one that produces the largest similarity measure. Similar to the correlation-based approach, the feature-based approach also has strengths and weaknesses.

**Strengths:**

+   - It is relatively insensitive to illumination differences in images.
+   - It works well with man-made scenes where lines are abundant.
+   - It works well on occluding boundaries (edges).
+   - It is usually faster than the correlation-based approach.

**Weaknesses:**

+   - It only produces a small number of matches; therefore, many points in the reference image may not have motion vectors.