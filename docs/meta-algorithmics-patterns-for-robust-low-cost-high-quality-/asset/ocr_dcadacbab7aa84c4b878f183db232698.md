Table 5.14 Effect of overlapped parallelism on a biometric surveillance process. The images are analyzed without subsegmentation (Case 1); subsegmented into 4, 9, or 16 equally sized subimages (Cases 2–4) without overlap; subsegmented into 4, 9, or 16 equally sized subimages with 20% neighboring overlap (Cases 5–7); or subsegmented into 4, 9, or 16 equally sized subimages with 50% neighboring overlap (Cases 8–10). The percent image area and area overlap are given by "%Span" and "%Overlap" columns, respectively. The throughput improvement for each subsegment, overall accuracy (A) and overall throughput improvement (OTI) are given in the remaining columns. See text for details

| Case | Subsegments | %Span | %Overlap | Throughput Improvement by Subsegment | A | OTI |
|---|---|---|---|---|---|---|
| 1 | 1 | 100.0 | 100 | 1.0× | 0.931 | 1.000 |
| 2 | 4 | 50.0 | 100 | 7.2× | 0.857 | 1.800 |
| 3 | 9 | 33.3 | 100 | 27.4× | 0.829 | 3.044 |
| 4 | 16 | 25.0 | 100 | 54.6× | 0.798 | 3.413 |
| 5 | 4 | 60.0 | 144 | 4.2× | 0.907 | 1.050 |
| 6 | 9 | 40.0 | 144 | 15.6× | 0.889 | 1.733 |
| 7 | 16 | 30.0 | 144 | 35.4× | 0.877 | 2.213 |
| 8 | 4 | 75.0 | 225 | 2.1× | 0.926 | 0.525 |
| 9 | 9 | 50.0 | 225 | 7.2× | 0.914 | 0.800 |
| 10 | 16 | 37.5 | 225 | 19.6× | 0.903 | 1.225 |

Table 5.15 Optimizing the parallelism by component approach of Table 5.14 through the use of three different figures of merit (FoMs). The first, A x OTI, is concerned with the product of accuracy and throughput. The second, (A/OTI) + E, is an estimate of the time to successfully analyze all of the faces in the image. The third, OTI x (E/Emin), penalizes the system in direct proportion to throughput and to relative error rate. See text for details

| Case | A (Overall Accuracy) | E (Error Rate) | OTI (Overall Throughput Improvement) | FoM, A x OTI | FoM, (A/OTI) + E | FoM, OTI x (E/Emin) |
|---|---|---|---|---|---|---|
| 1 | 0.931 | 0.069 | 1.000 | 0.931 | 1.000 | 1.000 |
| 2 | 0.857 | 0.143 | 1.800 | 1.543 | 0.619 | 0.869 |
| 3 | 0.829 | 0.171 | 3.044 | 2.524 | 0.443 | 1.228 |
| 4 | 0.798 | 0.202 | 3.413 | 2.724 | 0.436 | 1.166 |
| 5 | 0.907 | 0.093 | 1.050 | 0.952 | 0.957 | 0.779 |
| 6 | 0.889 | 0.111 | 1.733 | 1.541 | 0.624 | 1.077 |
| 7 | 0.877 | 0.123 | 2.213 | 1.941 | 0.519 | 1.241 |
| 8 | 0.926 | 0.074 | 0.525 | 0.486 | 1.838 | 0.490 |
| 9 | 0.914 | 0.086 | 0.800 | 0.728 | 1.229 | 0.642 |
| 10 | 0.903 | 0.097 | 1.225 | 1.106 | 0.834 | 0.871 |