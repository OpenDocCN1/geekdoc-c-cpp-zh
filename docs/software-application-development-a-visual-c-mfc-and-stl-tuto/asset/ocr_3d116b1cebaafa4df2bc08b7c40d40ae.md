```
// Constructor args. for CBlock
AssignBlockPosition(block_posn);
// Constructor args. for CBlockShape
EBlockShape e_block_shape = e_rectangle;
// Construct a new subsystem block
// CBlock *p_block = new CSubsystemBlock();
CBlock *p_block = new CSubsystemBlock(&GetSystemModel()),
        block_posn, e_block_shape);
// Add the new block to the system model block list.
GetSystemModel().GetBlockList().push_back(p_block);
}
```

Add a new constructor function to the CSubsystemBlock class with prototype, CSubsystemBlock::CSubsystemBlock(CSystemModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape), and member initialization: CBlock(pParentSystemModel, blk_posn, e_blk_shape). Edit the constructor as shown.

```
CSubsystemBlock::CSubsystemBlock(CSystemModel *pParentSystemModel, CPoint
blk_posn, EBlockShape e_blk_shape) :
CBlock(pParentSystemModel, blk_posn, e_blk_shape)
{
    SetBlockName("subsystem_block");
}
```

# 3.5.3.8 Construction of a Subsystem in Block

Add a public member function to the CDiagramEngDoc class with prototype, void CDiagramEngDoc::ConstructSubsystemInBlock(void), and edit the function as follows.

```
void CDiagramEngDoc::ConstructSubsystemInBlock()
{
    CPoint block_posn;
    // AfxMessageBox("\n CDiagramEngDoc::ConstructSubsystemInBlock()\n",
    MB_OK, 0);
    // Constructor args. for CBlock
    AssignBlockPosition(block_posn);
    // Constructor args. for CBlockShape
    EBlockShape e_block_shape = e_rectangle;
    // Construct a new subsystem in block
    // CBlock *p_block = new CSubsystemInBlock(&GetSystemModel()),
    CBlock *p_block = new CSubsystemInBlock(&GetSystemModel()),
        block_posn, e_block_shape);
    // Add the new block to the system model block list.
    GetSystemModel().GetBlockList().push_back(p_block);
}
```

Add a new constructor function to the CSubsystemInBlock class with prototype, CSubsystemInBlock::CSubsystemInBlock(CSystemModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape), and member initialization: CBlock(pParentSystemModel, blk_posn, e_blk_shape). Edit the constructor as shown.