details of the algorithms used in each unit. We will also see additional possibilities for creating images by working directly in the frame buffer.

# SUGGESTED READINGS

Carlbom and Paciorek [Car78] discuss the relationships between classical and computer viewing. Rogers and Adams [Rog90] give many examples of the projection matrices corresponding to the standard views used in drafting. Foley et al. [Fol90], Watt [Wat00], and Hearn and Baker [Hea04] derive canonical projection transformations. All follow a PHIGS orientation, so the API is slightly different from the one used here, although Foley derives the most general case. The references differ in whether they use column or row matrices, in where the COP is located, and in whether the projection is in the positive or negative z-direction. See the OpenGL Programming Guide [Shi10] for a further discussion of the use of the model-view and projection matrices in OpenGL.

# EXERCISES

+   4.1 Not all projections are planar geometric projections. Give an example of a projection in which the projection surface is not a plane and another in which the projectors are not lines.

+   4.2 Consider an airplane whose position is specified by the roll, pitch, and yaw and by the distance from an object. Find a model-view matrix in terms of these parameters.

+   4.3 Consider a satellite orbiting the earth. Its position above the earth is specified in polar coordinates. Find a model-view matrix that keeps the viewer looking at the earth. Such a matrix could be used to show the earth as it rotates.

+   4.4 Show how to compute u and v directions from the VPN, VRP, and VUP using only cross products.

+   4.5 Can we obtain an isometric of the cube by a single rotation about a suitably chosen axis? Explain your answer.

+   4.6 Derive the perspective-projection matrix when the COP can be at any point and the projection plane can be at any orientation.

+   4.7 Show that perspective projection preserves lines.

+   4.8 Any attempt to take the projection of a point in the same plane as the COP will lead to a division by zero. What is the projection of a line segment that has endpoints on either side of the projection plane?

+   4.9 Define one or more APIs to specify oblique projections. You do not need to write the functions; just decide which parameters the user must specify.

+   4.10 Derive an oblique-projection matrix from specification of front and back clipping planes and top-right and bottom-left intersections of the sides of the clipping volume with the front clipping plane.