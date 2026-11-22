![](bbox=[0.24, 0.09, 0.81, 0.31])

After understanding the basic properties related to cameras, in the next section, we will explore in depth how cameras project a 3D world onto a 2D plane.

# Projecting a 3D world onto a 2D screen

Camera projection in 3D graphics is the process of transforming 3D coordinates into 2D coordinates, so they can be displayed on a flat screen. This transformation simulates how a camera sees the 3D world, and it's essential for creating a realistic or visually approximate view of a scene.

Projecting a 3D world onto a 2D screen in Knight involves two major mathematic transformations that convert object coordinates into pixel coordinates, as we will see in the subsequent paragraphs.

The first step of transformation involves a model-view matrix, which positions and orients the entire scene as seen from the camera. The model-view matrix is the combination of the following:

+   - **Model matrix:** This transforms the object from its local coordinate space to the world coordinate space. It includes translation, rotation, and scaling transformations for each object in the scene. This process is done when the Update() function of the Knight app class is called. It will call the _Scene object's Update() function to traverse the entire scene hierarchy. Knight handles this calculation for you.
+   - **View matrix:** This transforms world coordinates into the camera's coordinate space. This matrix is created based on the camera's position, target, and up vector. Knight internally calls raylib's BeginCamera3D() to build the view matrix based on the camera's position and orientation, so you don't need to create the view matrix manually.