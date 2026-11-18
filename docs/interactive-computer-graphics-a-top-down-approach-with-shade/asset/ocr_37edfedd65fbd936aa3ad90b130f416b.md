the transformations between frames. Some will best be carried out in the application, others in a shader.

As we develop a method for specifying and carrying out transformations, we should emphasize the importance of state. Although very few state variables are pre-defined in OpenGL, once we specify various attributes and matrices, they effectively define the state of the system. Thus, when a vertex is processed, how it is processed is determined by the values of these state variables.

The two transformations we will use most often are the model-view transformation and the projection transformation. The model-view transformation brings representations of geometric objects from application or model frame to the camera frame. The projection matrix will both carry out the desired projection and also change the representation to clip coordinates. We will use only the model-view matrix in this chapter. The model-view matrix normally is an affine-transformation matrix and has only 12 degrees of freedom, as discussed in Section 3.7. The projection matrix, as we will see in Chapter 4, is also a 4 x 4 matrix, but it is not affine.

# 3.11.1 Current Transformation Matrices

The generalization common to most graphics systems is of a current transformation matrix (CTM). The CTM is part of the pipeline (Figure 3.58); thus, if p is a vector specified in the application, then the pipeline produces Cp. Note that Figure 3.58 does not indicate where in the pipeline the current transformation matrix is applied. If we use a CTM, we can regard it as part of the state of the system.

First we will introduce a simple set of functions that we can use to form and manipulate 4 x 4 affine transformation matrices. Let C denote the CTM (or any other 4 x 4 affine matrix). Initially, we will set it to the 4 x 4 identity matrix; it can be reinitialized as needed. If we use the symbol <- to denote replacement, we can write this initialization operation as

```
C <- I.
```

The functions that alter C are of two forms: those that load it with some matrix and those that modify it by premultiplication or postmultiplication by a matrix. The three transformations supported in most systems are translation, scaling with a fixed point of the origin, and rotation with a fixed point at the origin. Symbolically, we can write these operations in postmultiplication form as

```
C <- CT,
```

```
C <- CS,
```

![](bbox=[0.07, 0.83, 0.6, 0.88])

FIGURE 3.58 Current transformation matrix (CTM).