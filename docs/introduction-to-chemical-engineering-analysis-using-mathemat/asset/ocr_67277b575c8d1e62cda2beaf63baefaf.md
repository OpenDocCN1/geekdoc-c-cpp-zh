![](bbox=[0.22, 0.08, 0.78, 0.38])

For both reactors the volumes are identical, and that is critical to this comparison. If B (red - dark gray in the print version) were the species that we wished to produce, then for the same volume the CSTR with its perfect mixing produces a higher yield than does the PFR at the same volume and flow conditions. This is a consequence of the higher efficiency of the PFR. Notice, however, that if we made the PFR smaller by cutting it off at z = 0.3 for volume 1000/100 = 100, then it would be better for the production of B than the CSTR with a volume of 1000 for the production of B.

Next, we rewrite the two codes to handle another limiting case, that of parallel reactions of A to form either B or E with B reacting further to form E.

```
r_ab = k1 C_A; r_bd = k2 C_B;
A → B → D
r_ace = k3 C_A
E
```

We will take the magnitudes of the two rate constants to be the same as in the previous example, which makes the rate of formation of B a factor of two greater than the rate of formation of D. The codes are called "cstrABAD" and "pfrABAD."

```
Clear["Global" * "]
cstrABAD[k1_, k2_, k3_, q_, r_]:=
```