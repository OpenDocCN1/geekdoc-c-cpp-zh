```
```cpp
void CDiagramEngDoc::ConstructDerivativeBlock()
{
    CPoint block_posn;

    //AfxMessageBox("\n CDiagramEngDoc::ConstructDerivativeBlock()\n",
    //    MB_OK, 0);

    // Constructor args. for CBlock
    AssignBlockPosition(block_posn);

    // Constructor args. for CBlockShape
    CBlockShape e_block_shape = e_rectangle;

    // Construct a new derivative block
    // CBlock *p_block = new CDerivativeBlock();
    CBlock *p_block = new CDerivativeBlock(&GetSystemModel()),
        block_posn, e_block_shape);

    // Add the new block to the system model block list.
    GetSystemModel().GetBlockList().push_back(p_block);
}
```
```

Add a new constructor function to the CDerivativeBlock class, with prototype, CDerivativeBlock::CDerivativeBlock(CSystemModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape), and member initialization: CBlock(pParentSystemModel, blk_posn, e_blk_shape). Edit the function as shown.

```
```cpp
CDerivativeBlock::CDerivativeBlock(CSystemModel *pParentSystemModel,
    CPoint blk_posn, EBlockShape e_blk_shape) :
    CBlock(pParentSystemModel, blk_posn, e_blk_shape)
{
    SetBlockName("*derivative_block*");
}
```
```

# 3.5.3.2 Construction of a Divide Block

Add a public member function to the CDiagramEngDoc class, with prototype, void CDiagramEngDoc::ConstructDivideBlock(void), and edit the function as follows.

```
```cpp
void CDiagramEngDoc::ConstructDivideBlock()
{
    CPoint block_posn;

    //AfxMessageBox("\n CDiagramEngDoc::ConstructDivideBlock()\n",
    //    MB_OK, 0);

    // Constructor args. for CBlock
    AssignBlockPosition(block_posn);

    // Constructor args. for CBlockShape
    CBlockShape e_block_shape = e_rectangle;

    // Construct a new divide block
    // CBlock *p_block = new CDivideBlock();
    CBlock *p_block = new CDivideBlock(&GetSystemModel(), block_posn,
        e_block_shape);

    // Add the new block to the system model block list.
    GetSystemModel().GetBlockList().push_back(p_block);
}
```
```