The second step of transformation continues from the result of the previous step. Using the projection matrix takes the camera-space coordinates and maps them into clip space, applying either perspective or orthographic projection.

In 3D graphics and video game development, perspective projection and orthogonal (or orthographic) projection are two common techniques used to project 3D objects onto a 2D screen. Both methods have different characteristics and are used in different scenarios depending on the desired visual effect.

# Perspective projection

Perspective projection simulates how the human eye perceives the world, where objects appear smaller as they get farther from the camera. This type of projection introduces depth, creating a realistic sense of scale and distance. Figure 5.2 and Figure 5.4 are good examples of perspective projection for both a first-person view and a third-person view.

In perspective projection, each point in 3D space is scaled based on its distance from the camera. The further an object is, the more it is scaled down, resulting in a vanishing point effect.

The perspective projection can be represented by a matrix that includes the FOV, aspect ratio, and near and far clipping planes to define how much of the 3D world is visible on the screen:

![](bbox=[0.215, 0.513, 0.785, 0.683])

Sometimes, we may not want objects at varying distances from the camera to appear scaled differently. In such cases, we use orthographic projection.