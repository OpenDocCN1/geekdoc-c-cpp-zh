```
Algorithm 2 Computing flow for modified LASSO:
INPUT: Training Dictionary Dt, feature vector y, Dt(i) denotes the ith column of Dt, βi denotes the ith element in β
βall ← β
for all patches, Compute: p = (y - Dt × β) + βi × Dt(i) do
  for all i = 0, i < 1024; i ++ do
    Compute: Δi = Dt(i)^T × p
    Compute: βi:
    if Δi < -λ then
      βi = Δi + λ
    else if Δi > λ then
      βi = Δi - λ
    else
      βi = 0
    end if
  end for
end for
OUTPUT: Sparse prior β.
```

putation, we skip the redundant computation ||GDtβ - v||_2^2 < ε2 to simplify the flow. For the computation v = Mβ + p in Step 5, we update one element of β in each iteration. As for the LASSO method, the computation Dt × β for all patches is heavy. So we update the computation of matrix-vector multiplication by temp = temp - Dt(i) × (βi - βi,add) in each iteration.

For each patch's sparse priors computation, it needs the if-else condition's computation. Since the branch operations may lead to divergent, we replace the condition selection if-else with the following computation to further speed up the process:

```
(((int)(abs(Δi) > λ)) × (((int)(Δi > 0)) × (Δi - λ)
+ (1 - ((int)(Δi > 0))) × (Δi + λ)))
```

# 3 Experiment Result

This paper focus on reducing the processing time for the algorithm. We test two different patch sizes. The original patch size is 5×5. We also test the patch size 4×4 to fit the hardware architecture. The experiments are taken on a computer with Intel Xeon CPU 3.6GHz and 8GB memory, with the Nvidia Tesla C2075 GPU card. We test 20 128 × 128 images with the scaling factor 2, with patch size of 5 × 5 and 4 × 4. The algorithms are implemented with MATLAB, C++, and CUDA, and the average processing time is shown in Table 1.

The RMSE results for some test images with two patch sizes are shown in Table 2 and Table 3. The average PSNR gains are listed in Table 4. Indicators