Step 10: If Depth_CU == 3, go to Step 11. Otherwise, jump to Step 12.

Step 11: Add 1 to Depth_CU, move to the subCU.

Step 12: Check Intra 4x4 mode, perform 35 prediction modes and get 3 MPM mode candidates.

Step 13: Determine the best prediction mode and CU depth level.

![](bbox=[0.1, 0.18, 0.9, 0.63])

# Fig. 5. Flowchart of our proposed algorithm

This paper proposes a fast intra prediction algorithm which is mainly composed of the early split to speed up and early terminate the processing to save the computational resources. The contributions can be summarized as the following.

+   1. According to the analytical results, the reordered priority of candidates can shrink the coding complexity and maintain a good predicted probability with the candidates shortened from 35 to 12 when the Depth_CU is equal to the Depth_pre - 1 or non-directional LCU.

+   2. RD_pred[Depth_CU] is precisely predicted by the RD-costs of the co-located CU and neighboring CUs for early termination and maximum 2 CU depth levels saving is achieved.