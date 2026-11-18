```
E_{gradient} = \frac{1}{5} \sum_{a=1}^5 I(I(P_i - \alpha m P_i) - I(P_i + \alpha m P_i)) \quad (5)

E_{shape} = - \sum_{j \in Nei(i)} \left| \left( \frac{P_j - P_i}{\|P_j - P_i\|} \right) \cdot \left( \frac{\bar{P}_j - \bar{P}_i}{\|\bar{P}_j - \bar{P}_i\|} \right) \right| \quad (6)
```

$E_{gradient}$ evaluates the gradient based on intensity differences between pixels inside and outside of the model. $E_{shape}$ is designed to have stationary changes between consecutive iteration. In the two energy terms, $P_i$ is the control point of the model, $\bar{P}_i$ is the control point of the transformed model in the previous iteration, $I(P_i)$ is the intensity of control point $P_i$, $m$ is the unit normal vector at $P_i$. Moreover, $|P_i|$ and $Nei(i)$ are the magnitude and the neighborhood of $P_i$, respectively. $\|P_j - P_i\|$ is the length of $P_j - P_i$.

# 2.2 Shape Deformation

After determining the best position of the model, the shape of the tooth is segmented by model deformation. The tooth contour can be approximated by [2]:

```
\mathbf{X} = \mathbf{x} + \mathbf{Pb} \quad (7)
```

where $\mathbf{x}$ is the tooth model located at the optimized position, $\mathbf{P} = (\mathbf{p}_1 \mathbf{p}_2 \dots \mathbf{p}_t)$ is the matrix of the first $t$ eigenvectors, and $\mathbf{b} = (b_1 b_2 \dots b_t)^T$ is a vector of weights. The deformed shape is determined by the energy function the same as the one described in the previous subsection, whereas $\bar{p}_i$ in the energy term $E_{shape}$ for shape deformation is now the model at the optimized position.

# 3 Experimental Results

The experimental images include 11 images of incisor impaction and 28 images of canine impaction. Each image contains six teeth: left/right central incisors, left/right lateral incisors, and left/right canines. Fig. 1 shows two examples of the obtained tooth contours. It can be seen that the obtained contours are close to the actual boundary. The left central incisor of the lower image is impacted and the shape is quite different from a normal tooth so this tooth is not segmented.