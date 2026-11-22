![](bbox=[0.26, 0.12, 0.73, 0.58])

**FIGURE 7.11**
Lossy compression of a face by expanding the image in the basis of top-k eigenfaces. When using all eigenvectors we can perfectly reconstruct the original image (lower right corner). The images have been sampled at a resolution of n = 109 × 89 = 9701 pixels. Thus the image assembled with 1000 basis vectors (lower left corner) corresponds to a compression ratio of roughly 1:10. The female bias in the Celeba dataset is clearly observable when using only a few eigenvectors since the mean image dominates the reconstruction. The ripple effect for k = 1000 is caused by the sub-optimal alignment of the face.

where \(\langle \cdot | \cdot \rangle\) denotes the standard scalar product in Euclidean space. The reconstruction of the original image _v_ is straightforward – we simply expand the mean adjusted image <o>_v_</o> in the basis of eigenvectors:

```
\( v = \mu + \overline{v} \approx \mu + \sum_{i=0}^{k-1} f_i \cdot u^{(i)} = \mu + \sum_{i=0}^{k-1} [\overline{v}|u^{(i)}] \cdot u^{(i)} . \quad (7.14) \)
```

Note that in the case _k_ = _n_ we can reconstruct _v_ perfectly since we have expanded it in a complete basis of _n_ linearly independent vectors (_u_<sup>(0)</sup>, ..., _u_<sup>(_n_-1)</sup>). For _k_ < _n_ we obtain a lossy approximation of the original image (see Fig. 7.11).