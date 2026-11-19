$$\frac{d\Phi_D}{d\tau} = \frac{k_B}{k_A} \Phi_B$$

Now the ratio of $\frac{k_B}{k_A}$ is not a reciprocal of an equilibrium constant since both reactions are considered to be irreversible. It is simply the ratio of the rate constants, and we will leave it as such.

```
Clear["Global`*"]

ka=.

kb=.

\(\Phi\)ao=.

sersol1 = Simplify[

DSolve[

({\(\Phi\)a'[\(\tau\)] == - \(\Phi\)a[\(\tau\)],

\(\Phi\)b'[\(\tau\)] == + \(\Phi\)a[\(\tau\)] - \(\frac{k_B}{k_A}\) \(\Phi\)b[\(\tau\)],

\(\Phi\)d'[\(\tau\)] == + \(\frac{k_B}{k_A}\) \(\Phi\)b[\(\tau\)],

\(\Phi\)a[0] == \(\Phi\)ao,

\(\Phi\)b[0] == 0,

\(\Phi\)d[0] == 0,),

({\(\Phi\)a[\(\tau\)], \(\Phi\)b[\(\tau\)], \(\Phi\)d[\(\tau\)]),

\(\tau\)]

];

\(\Phi\)A[r_]:=sersol1[[1]][[1]][[2]]

\(\Phi\)B[r_]:=sersol1[[1]][[2]][[2]]

\(\Phi\)D[r_]:=sersol1[[1]][[3]][[2]]

\(\Phi\)a[r_]:==\(\Phi\)A[r]

\(\Phi\)b[r_]:==\(\Phi\)B[r]

\(\Phi\)d[r_]:==\(\Phi\)D[r]
```