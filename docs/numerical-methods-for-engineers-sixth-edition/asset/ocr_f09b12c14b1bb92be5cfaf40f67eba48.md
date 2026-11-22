10 min for reactor 3 to about 70 min for reactor 5. The response times of reactors 4 and 5 are of particular concern because the two outflow streams for the system exit these tanks. Thus, a chemical engineer designing the system might change the flows or volumes of the reactors to speed up the response of these tanks while still maintaining the desired outputs. Numerical methods of the sort described in this part of the book can prove useful in these design calculations.

Further insight into the system's response characteristics can be developed by computing its eigenvalues. First, the system of ODEs can be written as an eigenvalue problem as

| 0.12 - λ | 0 | -0.02 | 0 | 0 |
| -0.15 | 0.15 - λ | 0 | 0 | 0 |
| 0 | -0.025 | 0.225 - λ | 0 | 0 |
| 0 | 0 | -0.1 | 0.1375 - λ | -0.025 |
| -0.03 | -0.01 | 0 | 0 | 0.04 - λ |

where λ and {e} are the eigenvalue and the eigenvector, respectively.

A package like MATLAB software can be used to very conveniently generate the eigenvalues and eigenvectors,

```
>> a=[0.12 0.0 0.0 -0.02 0.0 0.0;-15 0.15 0.0 0.0 0.0 0.0;0.0 -0.25 0.25 0 0 0; 0.0 0.0 0.0 -0.1 0.13775 -0.025;-0.03 -0.01 0.0 0.0 0.04];
>> [e,l]=eig(a)
e =
         0         0   -0.1228   -0.1059    0.2490
         0         0    0.2983    0.5784    0.8444
         0         0    0.5637    0.3041    0.1771
   1.0000    0.2484   -0.7604   -0.7493    0.3675
         0    0.9687    0.0041   -0.0190   -0.2419
1 =
   0.1375         0         0         0         0
         0    0.0400         0         0         0
         0         0    0.2118         0         0
         0         0         0    0.1775         0
         0         0         0         0    0.1058
```

The eigenvalues can be interpreted by recognizing that the general solution for a system of ODEs can be represented as the sum of exponentials. For example, for reactor 1, the general solution would be of the form

c₁ = c₁₁e⁻λ₁ᵗ + c₁₂e⁻λ₂ᵗ + c₁₃e⁻λ₃ᵗ + c₁₄e⁻λ₄ᵗ + c₁₅e⁻λ₅ᵗ

where cᵢⱼ is the part of the initial condition for reactor i that is associated with the jth eigenvalue. Thus, because, for the present case, all the eigenvalues are positive (and hence negative in the exponential function), the solution consists of a series of decaying exponentials. The one with the smallest eigenvalue (in our case, 0.04) will be the slowest. In some