![](bbox=[0.31, 0.12, 0.81, 0.23])

transformation, they will be represented in eye or camera coordinates. The second step is the application of the projection transformation. This step applies the specified projection—orthographic or perspective—to the vertices and puts objects within the specified clipping volume into the same clipping cube in clip coordinates. One of the functions of either projection will be to allow us to specify a view volume in camera coordinates rather than having to scale our object to fit into the default view volume. These transformations are shown in Figure 4.11.

What we have called the current transformation matrix will be the product of two matrices: the model-view matrix and the projection matrix. The model-view matrix will take vertices in object coordinates and convert them to a representation in camera coordinates and thus must encapsulate the positioning and orientation of the camera. The projection matrix will both carry out the desired projection—either orthogonal or perspective—and convert a viewing volume specified in camera coordinates to fit inside the viewing cube in clip coordinates.

# 4.3 POSITIONING OF THE CAMERA

In this section, we deal with positioning and orientation of the camera; in Section 4.4, we discuss how we specify the projection. Although we will focus on an API that will work well with OpenGL, we also will examine briefly a few other APIs to specify a camera.

# 4.3.1 Positioning of the Camera Frame

![](bbox=[0.05, 0.66, 0.25, 0.88])

As we saw in Chapter 3, we can specify vertices in any units we choose, and we can define a model-view matrix by a sequence of affine transformations that repositions these vertices. The model-view transformation is the concatenation of a modeling transformation that takes instances of objects in object coordinates and brings them to the world frame. The second part transforms world coordinates to eye coordinates. Because we usually do not need to access world coordinates, we can use the model-view matrix rather than separate modeling and viewing matrices.

Initially, we set the model-view matrix to an identity matrix, so the camera and the object are identical. Hence, the camera is initially pointing in the negative z-direction (Figure 4.12). In most applications, we model our objects as being located around the origin, so a camera located at the default position with the default orientation does not see all the objects in the scene. Thus, either we must