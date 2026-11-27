Two for loops are used: the first iterates through the list of Source-to-Output-block tours and the second iterates over the list of Source-to-loop-repeated-block tours, stored respectively, in "m_lstSourceOutputTour" and "m_lstSourceLoopTour". The integer tour array "tour_vec" is obtained via a call to GetTourVector(), and this is converted to a block list through a call to ConvertIntegerTourToBlockList().

For each Source-to-Output-block tour or Source-to-loop-repeated-block tour, a for loop is executed to iterate n - 1 times, where n is the number of blocks in the list: this is done since a final Output block does not generate an output signal and a final loop-repeated block would already have been encountered earlier in the tour and its output signal data generated. Hence, the final block of a tour is not operated upon since the output data are not required. The block list iterator is incremented at the end of each for loop.

If the current block already has valid output-connection-based CSignal data, then no action is required to generate a signal, otherwise, three conditional clauses are processed: (1) if the current block is a Sum block, then output signal data from the previous block are simply transferred to the output signal data of the Sum block, since the dimensionality of the data would be unchanged; (2) if the block is a Divide block, then user-specified output signal data should already have been explicitly entered, and, hence, an error message is generated; and (3) for all other blocks, the OperateOnData() function is called and the validity of the operation assessed.

The developer will have noticed the call CheckBlockOutputSignalDataValidity() in the function mentioned earlier. The purpose of the CheckBlockOutputSignalDataValidity() function in the context of preliminary signal propagation (PreliminarySignalPropagation()) is to determine whether preliminary signal data already exist for an output-connection object of a particular block. If so, then the block's OperateOnData() function need not be executed and signal generation/propagation can progress to the next block in the block list, and if not, then OperateOnData() should be executed to generate output-connection-based CSignal data.

Hence, add a public member function to the CBlock class with prototype int CBlock:: CheckBlockOutputSignalDataValidity(void). Edit the function as shown to check output-connection-based CSignal member validity.

```
int CBlock::checkCBlockOutputSignalDataValidity()
{
    int valid = 0;
    list<CConnection*>::iterator it_con; // (0) invalid, (1) valid
    vector<CPort*>::iterator it_port; // iterator for vector of CPort ptrs.
    vector<CPort*> vector_of_output_ports = GetVectorOfOutputPorts();
    // vector of output ports
    // Get connection list
    list<CConnection*> &con_list = m_pParentSystemModel->
    >GetConnectionList();
    // -- CHECK OUTPUT CONNECTION SIGNAL DATA VALIDITY
    // Iterate over output ports
    for(it_port = vector_of_output_ports.begin(); it_port != vector_of_output_ports.end(); it_port++)
    {
        // Iterate over list of connections
        for(it_con = con_list.begin(); it_con != con_list.end(); it_con++)
        {
            // If connection attached to output port: either directly or
            INDIRECTLY through a bend point
```