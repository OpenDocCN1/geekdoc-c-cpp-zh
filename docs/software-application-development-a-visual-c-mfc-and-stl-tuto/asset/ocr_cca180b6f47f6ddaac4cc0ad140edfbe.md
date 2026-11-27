```
if(valid <= 0) // OPERATIONAL ERROR: ABORT SIGNAL
PROPAGATION
{
sMsgTemp.Format("\n PreliminarySignalPropagation()
"\n");
sMsg += sMsgTemp;
sMsgTemp.Format("\n WARNING! Unsuccessful
(non-Output) block operation!\n");
sMsg += sMsgTemp;
sMsgTemp.Format("Aborting signal propagation!\n");
sMsg += sMsgTemp;
AfxMessageBox(sMsg, nType, nIDHelp); // msg. box
valid = 0;
return valid; // abort fn
}
}// end valid
it_blk++; // increment block list iterator at end of "for j"
loop
}// end j
}// end i
// ITERATE THROUGH ALL SOURCE-TO-LOOP-REPEATED-BLOCK TOURS
tour_type = 1;
for(i=0; i<n_INSourceLoopTours; i++)
{
// Get the tour vector and convert it into a block list
tour_vec = GetTourVector(tour_type, i);
ConvertIntegerTourToBlockList(tour_vec, tour_blk_list);
it_blk = tour_blk_list.begin(); // init. iterator to be at the
start of the list
// ITERATE THROUGH THE LIST A NUMBER OF TIMES = size - 1.
for(j = 1; j < tour_blk_list.size(); j++)
{
valid = (*it_blk) ->CheckBlockOutputSignalDataValidity();
//sMsgTemp.Format("%d, %d, %s, valid = %d\n", tour_type, i,
(*it_blk) ->GetBlockName(), valid);
//sMsg += sMsgTemp;
if(!valid) // if there does not exist output signal data
{
if((*it_blk) ->GetBlockName() == "sum_block") // skip sum
blocks but to transfer signals directly
{
prev_blk = it_blk;
prev_blk--;
TransferSignalDataToAnotherConnection(*prev_blk,
*it_blk);
valid = 1;
}
else if((*it_blk) ->GetBlockName() == "divide_block")
// skip divide blocks since output signal data already
provided by user
```