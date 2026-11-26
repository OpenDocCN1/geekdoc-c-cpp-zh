+   - Cylindrical obstacle COk is defined when the coordinates of the centres of its bases and its radius are known. It is characterized by means of
+   - Centre of base 1 for cylinder k: c1kCO = (c1xkCO c1ykCO c1zkCO)
+   - Centre of base 2 for cylinder k: c2kCO = (c2xkCO c2ykCO c2zkCO)
+   - Radius of cylinder k: rkCO
+   Therefore COk = (c1kCO, c2kCO, rkCO). See Fig. 3

![](bbox=[0.41, 0.22, 0.59, 0.37])

Fig. 3. Generic Cylindrical obstacle COk.

+   - Prismatic obstacle POi is defined when four points located in the vertices of the rectangular prism are known so that vectors that are perpendicular to each other can be drawn up. It is characterized by means of
+   - Point a of prism: a1POi = (a1xPOi a1yPOi a1zPOi)
+   - Point q1 of prism: q11POi = (q11xPOi q11yPOi q11zPOi)
+   - Point q2 of prism: q21POi = (q21xPOi q21yPOi q21zPOi)
+   - Point q3 of prism: q31POi = (q31xPOi q31yPOi q31zPOi)
+   Therefore POi = (a1POi, q11POi, q21POi, q31POi). See Fig. 4

![](bbox=[0.3, 0.56, 0.68, 0.76])

Fig. 4. Generic Prismatic obstacle POi.

# 5. Discretizing the workspace

With the purpose of working with a limited number of configurations, the generation of a discrete workspace that represents the possible positions of the end-effector of the robot is considered. To do this, a rectangular prism with its edges parallel to the axes of the