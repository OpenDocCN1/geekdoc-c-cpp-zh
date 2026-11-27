Solution. We begin by eliminating the first variable from the equations below the first equation:

[ 1 -1 1 3 0 3 6 ]
[ 0 0 0 0 0 -5 -5 ]
[ 0 0 2 2 -2 3 7 ]
[ 0 0 -3 -3 3 -12 -18 ]
R_2 \to R_2 - 2R_1
R_3 \to R_3 + R_1
R_4 \to R_4 - 4R_1

[ 1 -1 1 3 0 3 6 ]
[ 0 0 1 1 -1 4 6 ]
[ 0 0 2 2 -2 3 7 ]
[ 0 0 0 0 0 -5 -5 ]
R_4 \to R_4/(-3)
R_2 \leftrightarrow R_4

[ 1 -1 1 3 0 3 6 ]
[ 0 0 1 1 -1 4 6 ]
[ 0 0 0 0 0 -5 -5 ]
[ 0 0 0 0 0 -5 -5 ]
R_3 \to R_3 - 2R_2

[ 1 -1 1 3 0 3 6 ]
[ 0 0 1 1 -1 4 6 ]
[ 0 0 0 0 0 1 1 ]
[ 0 0 0 0 0 0 0 ]
R_4 \to R_4 - R_3
R_3 \to R_3/(-5)

This is the echelon form. In producing the reduced echelon form, it is usually most efficient to begin with the last nonzero row and work from the bottom up. Thus, we subtract multiples of row 3 from the rows above it, yielding

[ 1 -1 1 3 0 0 3 ]
[ 0 0 1 1 -1 0 2 ]
[ 0 0 0 0 0 1 1 ]
[ 0 0 0 0 0 0 0 ]
R_2 \to R_2 - 4R_3
R_1 \to R_1 - 3R_3

Next, we subtract row 2 from row 1. This is the reduced echelon form.

[ 1 -1 0 2 1 0 1 ]
[ 0 0 1 1 -1 0 2 ]
[ 0 0 0 0 0 1 1 ]
[ 0 0 0 0 0 0 0 ]
R_2 \to R_1 - R_2