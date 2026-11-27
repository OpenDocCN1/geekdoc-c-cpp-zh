for an initial time \( t_0 \). The interested reader will appreciate the clarity with which Ogata presents his material, in particular, the consideration of the scalar case prior to the derivation of the aforementioned result (22.21). The scalar homogeneous equation considered is

\(\dot{x} = ax + bu\) (22.22)

and its solution for an initial time \( t_0 = 0 \) is

\( x(t) = e^{at}x(0) + e^{at} \int_0^t e^{-a\tau} bu(\tau) d\tau \) (22.23)

Once \( x(t) \) is determined, the computation of the output equation (22.18b) may then proceed, since now both the state vector \( x(t) \) and input vector \( u(t) \) are known. In which case, casting the system in the form (22.19) and computing this using Newton's method would be unnecessary.

The reason why Newton-method-based approach of iterative computation is introduced here is that a system of equations (represented by a block diagram) in general may not conform to a particular structure as is present in the linear nonhomogeneous state equation and output equation. Hence, a general method is required to compute the output signals \( y(t) \) as a result of block operations \( fQ(t) \) that may not necessarily be time invariant or even linear: the most general method would be one applicable to a non-memoryless, nonlinear, and time-variant dynamical system.

# 22.4.2 RESORTING OF THE BLOCK LIST

The block list, "m_lstBlock", is a list of pointers-to-CBlock (list<CBlock*> > m_lstBlock) and is a private member variable of the CSystemModel class. The order of the blocks in this list is that in which they were placed on the palette by the user in the drawing of the block diagram. However, to construct the system (22.17), the reader will have noticed that the Output block is omitted from the system of equations, since it does not produce an output signal that needs to be computed. Hence, for case of block management, a reordering of the block list can be performed that places the Constant, Linear Function, and Signal Generator (Source) blocks at the front of the list and the Output (Sink) block(s) (should there be more than one) at the back of the list. This will also help later with a block-operation centric signal propagation method that should commence from the Source blocks to obtain preliminary signal data values, i.e., an initial guess \( x_{k|k=0} \) to be used in the iterative Newton method (22.13).

Hence, to reorder the block list, (1) add a public member function to the CSysModel class with the prototype, void CSysModel::OrderBlockList(void), and edit this function as shown in the following, and (2) add two private integer member variables to the CSysModel class to hold the number of Source and Output blocks: "m_iNSourceBlocks" and "m_iNOutputBlocks", respectively.

```
void CSysModel::OrderBlockList()
{
    int k;
    int chk_list = 0; // flag to check blocks in block list
    CString blk_name; // block name
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp string
    UINT nType = MB_OK; // style of msg. box
    UINT nDhelp = 0; // help context ID for the msg
    list <CBlock *> ::iterator it_blk; // block list iterator
    list <CBlock *> ::reverse_iterator it_blk_r; // reverse iterator
    list <CBlock *> ::iterator it_tmp; // temporary iterator
```