The simultaneous equations for temperature distribution on the plate in Fig. 29.4 with an insulated lower edge can be written in matrix form as

```
[ 4  -1   -2 ]   [T10]   [75]
[-1   4  -1  -2 ]   [T20]   [0]
   [-1   4  -1  -2 ]   [T30]   [50]
-1   -1   4  -1  -1 ]   [T11]   [75]
   -1  -1   4  -1  -1 ]   [T21]   [0]
      -1  -1   4  -1  -1 ]   [T31]   [50]
         -1  -1   4  -1  -1 ]   [T12]   [75]
            -1  -1   4  -1  -1 ]   [T22]   [0]
               -1  -1   4  -1  -1 ]   [T32]   [50]
                  -1  -1   4  -1  -1 ]   [T13]   [75]
                     -1  -1   4  -1  -1 ]   [T23]   [100]
                        -1  -1   4  -1  -1 ]   [T33]   [150]
```

Note that because of the derivative boundary condition, the matrix is increased to 12 x 12 in contrast to the 9 x 9 system in Eq. (29.10) to account for the three unknown temperatures along the plate's lower edge. These equations can be solved for

```
T10 = 71.91   T20 = 67.01   T30 = 59.54
T11 = 72.81   T21 = 68.31   T31 = 60.57
T12 = 76.01   T22 = 72.84   T32 = 64.42
T13 = 83.41   T23 = 82.63   T33 = 74.26
```

# FIGURE 29.8 Temperature and flux distribution for a heated plate subject to fixed boundary conditions except for an insulated lower edge.

![](bbox=[0.45, 0.64, 0.8, 0.92])