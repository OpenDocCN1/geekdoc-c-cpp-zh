Producer writes 4 (buffer cells occupied: 1)
buffer cells:   4   2   3
---------------
R       W

Producer writes 5 (buffer cells occupied: 2)
buffer cells:   4   5   3
---------------
R       W

Consumer reads 4 (buffer cells occupied: 1)
buffer cells:   4   5   3
---------------
R       W

Producer writes 6 (buffer cells occupied: 2)
buffer cells:   4   5   6
---------------
W       R

Producer writes 7 (buffer cells occupied: 3)
buffer cells:   7   5   6
---------------
WR

Consumer reads 5 (buffer cells occupied: 2)
buffer cells:   7   5   6
---------------
W       R

Producer writes 8 (buffer cells occupied: 3)
buffer cells:   7   8   6
---------------
WR

Consumer reads 6 (buffer cells occupied: 2)
buffer cells:   7   8   6
---------------
R       W

Consumer reads 7 (buffer cells occupied: 1)
buffer cells:   7   8   6
---------------
R       W

Producer writes 9 (buffer cells occupied: 2)
buffer cells:   7   8   9
---------------
W       R

Consumer reads 8 (buffer cells occupied: 1)
buffer cells:   7   8   9
---------------
W       R