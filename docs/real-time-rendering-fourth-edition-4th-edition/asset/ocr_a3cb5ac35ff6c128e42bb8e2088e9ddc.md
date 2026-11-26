| Notation | Name | Characteristics |
|---|---|---|
| **T**(t) | translation matrix | Moves a point. Affine. |
| **R**\(_z\)(\(\rho\)) | rotation matrix | Rotates \(\rho\) radians around the \(z\)-axis. Similar notation for the \(y\)- and \(z\)-axes. Orthogonal & affine. |
| **R** | rotation matrix | Any rotation matrix. Orthogonal & affine. |
| **S**(s) | scaling matrix | Scales along all \(x\)-, \(y\)-, and \(z\)-axes according to **s**. Affine. |
| **H**\(_{ij}\)(\(s\)) | shear matrix | Shears component \(i\) by a factor \(s\), with respect to component \(j\). \(i, j \in \{x, y, z\}\). Affine. |
| \(\bar{\mathbf{E}}(h, p, r)\) | Euler transform | Orientation matrix given by the Euler angles head (yaw), pitch, roll. Orthogonal & affine. |
| **P**\(_o\)(\(s\)) | orthographic projection | Parallel projects onto some plane or to a volume. Affine. |
| **P**\(_p\)(\(s\)) | perspective projection | Projects with perspective onto a plane or to a volume. |
| **slerp**(**q**, **r**, \(t\)) | slerp transform | Creates an interpolated quaternion with respect to the quaternions **q** and **r**, and the parameter \(t\). |

Table 4.1. Summary of most of the transforms discussed in this chapter.

# ### 4.1.1 Translation

A change from one location to another is represented by a translation matrix, **T**. This matrix translates an entity by a vector **t** = (\(t_x, t_y, t_z\)). **T** is given below by Equation 4.3:

```
\mathbf{T}(t) = \mathbf{T}(t_x, t_y, t_z) = \begin{pmatrix} 1 & 0 & 0 & t_x \\ 0 & 1 & 0 & t_y \\ 0 & 0 & 1 & t_z \\ 0 & 0 & 0 & 1 \end{pmatrix}. \quad (4.3)
```

An example of the effect of the translation transform is shown in Figure 4.1. It is easily shown that the multiplication of a point **p** = (\(p_x, p_y, p_z, 1\)) with **T**(**t**) yields a new point **p**' = (\(p_x + t_x, p_y + t_y, p_z + t_z, 1\)), which is clearly a translation. Notice that a vector **v** = (\(v_x, v_y, v_z, 0\)) is left unaffected by a multiplication by **T**, because a direction vector cannot be translated. In contrast, both points and vectors are affected by the rest of the affine transforms. The inverse of a translation matrix is **T**\(^{-1}\)(**t**) = **T**(−**t**), that is, the vector **t** is negated.