![](bbox=[0.313, 0.123, 0.597, 0.345])

enough that we can move the viewer in real time and do interactive visualization. There is, however, an aliasing problem with this technique that depends on the angle the polygons make with the texture array.

# 11.12 IMAGE-BASED RENDERING

Recently there has been a great deal of interest in starting with a set of two-dimensional images and either extracting three-dimensional information or forming new images from them. This problem has appeared in many forms over the years. Some of the most important examples in the past have included the following:

+   - Using aerial photographs to obtain terrain information
+   - Using a sequence of two-dimensional X-rays to obtain a three-dimensional image in computerized axial tomography (CT)
+   - Obtaining geometric models from cameras in robotics
+   - Warping one image into another (morphing)

![](bbox=[0.05, 0.65, 0.25, 0.9])

Newer applications have focused on creating new images from a sequence of stored images that have been carefully collected. For example, suppose that we take a sequence of photographs of an object—a person, a building, or a CAD model—and want to see the object from a different viewpoint. If we had a three-dimensional model, we would simply move the viewer or the object and construct the new image. But what can we do if we have only two-dimensional information? These problems all fit under the broad heading image-based rendering. Techniques of computer graphics, image processing, and computer vision.

# 11.12.1 A Simple Example

We can get some idea of the issues involved by considering the problem shown in Figure 11.42. On the left is a perspective camera located at a point p1, and on the