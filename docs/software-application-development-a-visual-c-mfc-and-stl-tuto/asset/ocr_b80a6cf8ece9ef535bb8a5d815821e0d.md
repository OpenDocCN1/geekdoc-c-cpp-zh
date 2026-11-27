```
block_posn.y = top_spacing + (n_blocks/n_blks_in_row) * (height +
    blk_spacing) + 0.5*height;    // CoM of block at height*0.5
*/

// -- ASSIGN BLOCK POSITION FLEXIBLY (TO NOT OVERLAP EXISTING BLOCKS)
// IN THE EARLIEST AVAILABLE ROW/COL POSN.

// Get a copy of the blk_list in the system model
list<CBlk*> &blk_list = GetSystemModel().GetBlockList(); // MUST
// BE A REFERENCE!

dist_crit = width + blk_spacing;
n_blocks = blk_list.size();

// Check to see whether there are no blocks: if so, set the first
// block and return.
if(n_blocks == 0)
{
    block_posn.x = left_spacing + (n_blocks$n_blks_in_row) * (width +
    blk_spacing) + 0.5*width;    // CoM of block at width*0.5
    Block_posn.y = top_spacing + (n_blocks/n_blks_in_row) * (height +
    blk_spacing) + 0.5*height;    // CoM of block at height*0.5
    return;
}

// While not suitable row/col position has been found
while(posn_found == 0)
{
    // Iterate through the potential row/col positions, trying each
    // one against existing block positions
    for(i=0; i<large_no_of_blocks; i++)
    {
        trial_blk_posn.x = left_spacing + (i$n_blks_in_row) * (width +
        blk_spacing) + 0.5*width;    // CoM of block at width*0.5
        trial_blk_posn.y = top_spacing + (i/n_blks_in_row) * (height +
        blk_spacing) + 0.5*height;    // CoM of block at height*0.5

        // Iterate through the existing blocks to get the distance
        // from the trial temp_block_posn.
        too_close = 0;
        for(it_blk = blk_list.begin(); it_blk != blk_list.end();
            it_blk++)
        {
            blk_posn = (*it_blk)->GetBlockPosition();

            // Check the distance bw. trial posn and block posn
            dist = sqrt(pow((blk_posn.x - trial_blk_posn.x),2) +
            pow((blk_posn.y - trial_blk_posn.y),2));

            if(dist < dist_crit)
            {
                too_close = 1;    // if too close, then get another
                trial_blk_posn
                break;
            }
        }
    }
}
// end for it
```