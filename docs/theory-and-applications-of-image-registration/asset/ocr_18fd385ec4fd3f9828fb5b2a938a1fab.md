![](bbox=[0.112, 0.111, 0.433, 0.3])

**Figure 5.6** The circular window centered at a feature point is subdivided into a log-polar grid of 17 subwindows in the GLOH descriptor. Gradient directions in each subwindow are grouped into 16 directions, producing a descriptor with 17 × 16 = 272 values.

directions are determined with respect to the dominant direction within each of the 17 subregions and grouped into 16 directions. Therefore, assuming the dominant orientation of a window is θ₀ and the gradient direction at a pixel is θ, both measured in radians, the pixel is assigned to group 16((θ−θ₀)/2π).

The number of pixels within each subwindow contributing to each of the 16 directions is determined, producing 17 × 16 = 272 numbers overall, arranged in a vector in a prescribed order. All vectors obtained in an image are then subjected to principal component analysis (PCA), taking the coefficients of the 128 largest eigenvectors as the descriptor for the window.

Image descriptors are often constructed from elements of the same type, encoding one type of information about a neighborhood. To capture various types of information about a neighborhood, either a combination of different descriptors should be used [11] or a descriptor that is composed of different types of features is required. Next, a descriptor that is composed of features capturing complementary information about a neighborhood is described.

# #### 5.3.4 Composite Descriptors

If there is a need to find homologous points in images that are rotated with respect to each other, the descriptors associated with the points should be rotation invariant. There are many image features that are rotation invariant and can be made a part of a composite descriptor. Examples of rotationally invariant features are invariant moments, cornerness measures, power spectrum features, differential features, and spatial domain features.

# ##### 5.3.4.1 Hu Invariant Moments

Seven Hu invariant moments of orders two and three [12] were described in Section 3.3.1.3. Any number of the invariant moments can be made a part of a rotationally invariant composite descriptor.

# ##### 5.3.4.2 Complex Moments

Complex moments are defined by [13]

$$C_{pq} = Σ_x Σ_y (x+jy)^p (x−jy)^q f(x,y), (5.30)$$