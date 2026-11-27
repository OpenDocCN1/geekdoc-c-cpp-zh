```
CGainBlock::CGainBlock( CSystemModel *pParentSystemModel, CPoint blk_posn,
EBlockShape e_blk_shape ):
CBlock( pParentSystemModel, blk_posn, e_blk_shape )
{
    SetBlockName( "gain_block" );
}
```

# 3.5.2 CONSTRUCTION OF A SUM BLOCK

To construct a Sum block, the CDiagramEngDoc::ConstructSumBlock() function is to be completed and then called from with the CDiagramEngDoc::ConstructBlock() method. In addition, as for the construction of the Gain block introduced earlier, a new three-argument constructor function is required whose arguments completely define the CBLock-derived block.

First, add a public member function to the CDiagramEngDoc class with the prototype, void CDiagramEngDoc::ConstructSumBlock(void), and edit the function as follows.

```
void CDiagramEngDoc::ConstructSumBlock()
{
    CPoint block_posn;

    //AfxMessageBox( "\n CDiagramEngDoc::ConstructSumBlock()\n", MB_OK, 0 );

    // Constructor args. for CBlock
    AssignBlockPosition( block_posn );

    // Constructor args. for CBlockShape
    EBlockShape e_block_shape = e_ellipse;

    // Construct a new constant block
    // CBlock *p_block = new CSumBlock();
    CBlock *p_block = new CSumBlock( &(GetSystemModel() ), block_posn,
    e_block_shape );

    // Add the new block to the system model block list.
    GetSystemModel().GetBlockList().push_back( p_block );
}
```

Now, ConstructSumBlock() needs to be called from within the switch statement inside the function CDiagramEngDoc::ConstructBlock().

Finally, add a new constructor function to the CSumBlock class with prototype, CSumBlock::CSumBlock(CSystemModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape), and member initialization: CBlock(pParentSystemModel, blk_posn, e_blk_shape). Add the statement, SetBlockName("sum_block"), within the constructor as shown in the following.

```
CSumBlock::CSumBlock( CSystemModel *pParentSystemModel, CPoint blk_posn,
EBlockShape e_blk_shape ):
CBlock( pParentSystemModel, blk_posn, e_blk_shape )
{
    SetBlockName( "sum_block" );
}
```

“At last a confirmation!” Upon building and running the application and clicking on a Constant, Gain, or Sum block toolbar button, the blocks appear on the pallete as shown in Figure 3.3. Blocks are automatically assigned positions to fill up to 10 places per row: across the rows and down the