$q[K].Seg[j].se$, respectively. The energy of the segment of the net is $q[K].Seg[j].E$. From Figure 10.6, the following values are obtained:

q[K].nSeg = 3                 q[2].Seg[1].c = 6             q[2].Seg[1].E = +2
q[2].Seg[1].b = 4             q[2].Seg[2].c = 7             q[2].Seg[3].E = -1
q[2].Seg[1].b = 5             q[2].Seg[3].c = 10            q[2].Seg[3].E = +1
q[2].Seg[3].b = 6

Functions in Code10B are created according to specific jobs. Figure 10.10 is the organization of Code10B showing all the functions.

Code10B starts with the constructor CCode10B(), which creates the main window and defines the initial values of the left and right points of the single-row axis (home and end). The function also defines the values of the left points in the selection (Home) and energy scheme (eHome) areas. With these values, the width of each interval whnt of the single-row axis is computed.

The constructor calls Initialize() to initialize the values of the pins and several other variables. With these values, OnPaint() displays the boxes representing the pins in the selection area. This allows the selection of pins as pairs to form the nets through the left clicks of the mouse in OnLButtonDown(). A variable called bFlag changes values to indicate the control from the mouse click: bFlag = 0 means no activity, bFlag = 1 selects the left pin, while bFlag = 2 selects the right pin that completes the pairing. The number of selected nets is updated as nNets, which corresponds to the number of pairs of pins.

![](bbox=[0.15, 0.5, 0.85, 0.9])

FIGURE 10.10 Organization of Code10B.