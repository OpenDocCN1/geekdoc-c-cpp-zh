| Patch size | L1QP | Modified LASSO |
|---|---|---|
| 5x5 | 0.0184 | 0.0155 |
| 4x4 | 0.0157 | 0.0150 |

Table 5. The average SSIM gain for L1QP and modified LASSO with different size.

| | L1QP | Modified LASSO |
|---|---|---|
| FSIM | 0.027 | 0.024 |
| FSIMc | 0.023 | 0.022 |

Table 6. The average FSIM and FSIMc gain for L1QP and modified LASSO.

| Platform.method | Matlab | C++ | CUDA |
|---|---|---|---|
| LR patch computation | 17792ms | 9506.86ms | 664.406ms |
| Sparse Coefficient computation | 56819ms | 29384.84ms | 9107.492ms |
| HR patch computation | 2688ms | 216.065ms | 178.495ms |

Table 7. The processing time for reconstruction steps in different platform with patch size 5x5.

| platform.method | Matlab | C++ | CUDA |
|---|---|---|---|
| LR patch computation | 13248ms | 9122.74ms | 393.805ms |
| Sparse Coefficient computation | 53640ms | 28197.56ms | 8733.231ms |
| HR patch computation | 2343ms | 207.335ms | 89.726ms |

Table 8. The processing time for reconstruction steps in different platform with patch size 4x4.

composed by Low resolution(LR) patch computation, Sparse coefficient's(SC) computation and the reconstruction of high resolution(HR) patch's computation. The experiment results in different platform's processing time with patch size 5x5 and 4x4 are shown as Table 7 and Table 8, respectively. The reconstruction step's processing time results for the L1QP method and the modified LASSO method on GPU platform is shown in Table 9. According to the results in Table 7 and Table 8, the parallel computations compared with sequential computations have significant improvement in processing time. In Table 9, the improvement in processing time with modified LASSO compared with that of L1QP method is presented for each reconstruction step of Super-Resolution.