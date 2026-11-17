![](bbox=[0.106, 0.066, 0.893, 0.472])

**FIGURE 20.8:** Typical segmentation results with the features learned from stacked ISA integrating with the sparse representation-based label propagation [37], where the yellow contours are the estimated prostate boundary, and the red contours are the segmentation groundtruths. Each row represents a different patient.

The human spine usually consists of 24 articulated vertebrae, which can be grouped as cervical (C1-C7), thoracic (T1-T12), and lumbar (L1-L5) sections. These 24 vertebrae plus the fused sacral vertebrae (S1) are the targets of spine labeling in most clinical practices.

We define vertebral and intervertebral discs in \( V = \{v_i | i = 1 \dots N\} \) and \( D = \{d_i | i = 1 \dots N - 1\} \), where \( v_i \) is the \( i \)-th vertebra and \( d_i \) is the intervertebral disc between the \( i \)-th and \( i+1 \)-th vertebra. Here, \( v_i \in \mathbb{R}^3 \) is the vertebra center and \( d_i \in \mathbb{R}^9 \) includes the circle, orientation, and size of the disc. It is worth noting that \( i \) is not a simple index but bears anatomical definition. In this paper, without loss of generality, \( v_i \) is indexed in the order of vertebra from head to feet, e.g., \( v_1, v_{24}, v_{25} \) represents C1, L5, and S1, respectively.

Given an image \( I \), a spine detection problem can be formulated as the maximization of a posterior probability with respect to \( V \) and \( D \) as:

```
\( (V^*, D^*) = \arg \max_{V, D} P(V, D|I) \quad (20.2) \)
```

Certain vertebrae that appear either at the extremity of the entire vertebrae column, e.g., C2, S1, or at the transition regions of different vertebral sections, e.g., L1, have much better distinguishable characteristics (Figure 20.9(a)). The identification of these vertebrae helps in the labeling of others, and are defined as “anchor vertebrae.” The remaining vertebrae Figure 20.9(a) are grouped into a set of continuous “bundles” and hence defined as “bundle vertebrae.” Vertebrae characteristics are differ-