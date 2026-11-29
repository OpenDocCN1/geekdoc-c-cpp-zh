
c = t_x, (5.14)
d = s(sin θ + β cos θ), (5.15)
e = s(α sin θ + cos θ), (5.16)
f = t_y. (5.17)

If the cameras capturing images of a scene are not very far from the scene but the scene is flat, points in the images of the scene will be related by a *2-D projective transformation* also known as *homography*. The coordinates of homologous points in images related by a homography satisfy the following relations:

X = (a x + b y + c)/(g x + h y + 1), (5.18)
Y = (d x + e y + f)/(g x + h y + 1). (5.19)

The only property that is preserved under the projective transformation is collinearity. That is, a line segment in the scene is mapped to a line segment in its images. Similarly, a line segment in an image remains a line segment after transformation by a homography, although the length and orientation of the line may change.

Table 5.1 shows the invariant properties of images related by various transformation models and the number of unknown parameters in each transformation. The homography transformation preserves collinearity; the affine transformation, in addition to collinearity, preserves parallelism; the similarity transformation preserves angles in addition to parallelism and collinearity; the rigid transformation preserves all properties of the similarity transformation plus distances; and translation, in addition to preserving all properties of the rigid transformation, preserves image orientation.

| Transformation function | Invariant properties | Unknowns |
|---|---|---|
| Translation | Orientations, distances, and angles | 2 |
| Rigid | Distances and angles | 3 |
| Similarity | Angles | 4 |
| Affine | Parallelism | 6 |
| Homography | Collinearity | 8 |

The problem to be solved in point pattern matching is as follows. Given two sets of 2-D points, as shown in (5.1), and knowing the type of transformation relating the points, we would like to determine the parameters of the transformation. The transformation models considered in point pattern matching are those listed in Table 5.1.

If the point patterns are related by an unknown nonlinear transformation, homologous points in the images are determined by template matching, described in Section 5.6.

### 5.2.1 Parameter Estimation by Clustering

If two point sets are related by a transformation with a small number of parameters, first the independent parameters are determined one at a time and then the remaining parameters are determined. For example, if the images are related by a rigid transformation, since the parameters to be determined are translation and rotation, and rotation is independent of translation but translation is dependent on rotation, first rotation is determined and then translation is found.

Suppose points **p**₁ and **p**₂ are selected from set **P**, and points **P**₁ and **P**₂ are selected from set **P** (Fig. 5.1). If these points truly correspond, the angle θ between lines connecting the points will be the same as the rotational difference between the point sets. If there are many homologous points in the point sets, there will be many homologous lines in the point sets that produce the same angle θ. All homologous point pairs from the point sets produce angles that are the same as the rotational difference between the point sets. Point pairs from the two sets that do not correspond produce random angles. Therefore, if a histogram is created of angles between lines connecting random point pairs in the point sets, a peak will appear at the angle representing the rotational difference between the point sets.

The following algorithm determines the rotational difference θ between the point sets given in (5.1) by clustering. *H* is a histogram with 360 bins, with bin θ showing the number of line pairs from the two sets that make angle θ, t counts the number of line pairs tested so far, and t_m is the number of line pairs to be tested before finding the histogram’s most dominant peak.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_150_0.png)

Figure 5.1 When two point sets are related by a rigid transformation, the angle between homologous lines **p**₁**p**₂ and **P**₁**P**₂ determines the angle between the point sets. The dashed line in the right point set is parallel to line **p**₁**p**₂ in the left point set.

Since the point sets are related by a rigid transformation, distances between homologous point pairs in the point sets will be about the same. If the distance between the point pair selected in set p divided by the distance between the point pair selected in set P is between 1 − ε and 1 + ε, the angle θ between the lines is determined and H(θ) is incremented. Otherwise, new point pairs are selected from the two sets and the process is repeated. ε is a small error tolerance, such as 0.1. By ignoring point pairs from the two sets that have different distances, the process avoids entering angles that are not likely to represent the true rotational difference between the point sets to the histogram, sharpening the peak at the true rotational difference between the point sets.

### Algorithm 5.1a Determining rotational difference between two point sets by clustering

- 1. Allocate an integer array H with 360 entries and initialize all entries to 0. Also, let t = 0.
- 2. Select a pair of points in set p and denote them by p₁ and p₂ and select a pair of points in set P and denote them by P₁ and P₂.
- 3. If 1 − ε < |p₂ − p₁| / |P₂ − P₁| < 1 + ε, find angle θ required to rotate line p₁p₂ to have the same orientation as line P₁P₂ and go to Step 4. Otherwise, go to Step 2.
- 4. Increment H(θ) by 1. Also, increment t by 1 and if t ≥ t_m, go to Step 5; otherwise, go to Step 2.
- 5. If the highest count in histogram H appears at entry θ̂, return θ̂ as the most likely rotational difference between the point sets.

If the angle line p₁p₂ makes with the x-axis is θ_p, and the angle line P₁P₂ makes with the X-axis is θ_P, in Step 3, θ = θ_P − θ_p. Measuring angles in this manner allows the rotational difference between the point sets to vary between 0 and 2π.

Since the lines are not directed, if line p₁p₂ matches line P₁P₂, then line p₂p₁ also matches line P₂P₁. Therefore, if θ < π is the true rotational difference between the point sets, a peak will also be observed at θ + π with about the same height. This ambiguity will be removed later by choosing the angle that produces a stronger peak when determining the translational difference between the point sets.

If there are m points in p and n points in P and if half of the points in p also appear in P, on average, every two points that are randomly selected in p will have one correspondence in P. If four points are selected in p, on average, two of the points will have correspondences in P.

![](img/0903b744ebe6a3b6d2870cd9c53b3abc_152_0.png)

Figure 5.2 (a) Points in set 1. (b) Points in set 2. (c) Histogram of the angular difference of lines created by randomly selecting a point pair in each set. Peaks of about the same height are obtained at 30° and 210°.

When a point pair is selected in P that also appears in P, for each point in P, there will be a need to test n points in P to find its correspondence, and to find two points in P that correspond to two points in P. n^2 point pairs in P need to be tested. Therefore, the number of point pairs in the images to be tested to find a pair of homologous points is 4n^2. To find m/4 homologous points in the point sets, Steps 2-5 must be repeated mn^2 times. This shows that t_m = mn^2. Using the point sets depicted in Fig. 5.2a and b, the histogram shown in (c) is obtained when letting t_m = mn^2. The histogram shows two strong peaks at 30° and 210°.

t_x = X - x \cos \theta - y \sin \theta, (5.20)
t_y = Y + x \cos \theta - y \sin \theta. (5.21)

Selecting a point from each point set and assuming they correspond, parameters t_x and t_y can be determined from Eqs (5.20) and (5.21). Points that truly correspond will produce the same translation parameters, and points that do not correspond will produce translation parameters that randomly fill the parameter space. Selecting random points from the point sets, determining translation parameters t_x and t_y, and recording the results in a 2-D histogram, a peak will start to emerge after a sufficient number of iterations.

Considering a 2-D histogram of dimensions D x D where D = 2d + 1 and d is the larger of the number of rows and the number of columns in the test image. This allows t_x and t_y to vary between -d and d. The following algorithm provides the steps needed to find the translational difference between two point sets with a known rotational difference. T is a 2-D histogram of size D x D, t is a counter showing the number of random points from each set tested thus far, and t_m is the number of random points from each set to be tested before finding the translation parameters from the created histogram.
