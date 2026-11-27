```
if(too_close == 0)
{
    posn_found = 1;
    block_posn = trial_blk_posn;
    break;
} // end for i
} // end while
}
```

# 7.4 SUMMARY

Two different methods are presented for the placement of blocks on the palette: (1) a hypothetical interactive block positioning method and (2) an improved automatic block positioning method. The former method would place a selected block at the (user-defined) point of mouse-click left-button-down event on the palette. The latter process places blocks in an array, across the rows and down the columns, in the earliest available position on the palette such that the blocks are sufficiently spaced apart. The second method was implemented since it required the fewest changes to the existing program structure.