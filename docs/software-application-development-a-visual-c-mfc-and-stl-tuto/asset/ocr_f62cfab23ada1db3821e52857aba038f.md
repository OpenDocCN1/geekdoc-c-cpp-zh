```
AfxMessageBox(sMsg, nType, nIDHelp);
break;
}
return 0; // return int for error checking
}
```

Edit the CDiagramEngDoc::ConstructConstantBlock() function as shown in the following, to setup constructor arguments in preparation to construct a Constant block. The arguments are the address of the parent, CSystemModel object of the block, the CPoint, block position, “block_posn”, and the EBlockShape, block shape, “e_blk_shape”. The CSystemModel will be obtained shortly using a function named GetSystemModel(), the block position can be set to (1,1), and the block shape is “e_rectangle”.

```
void CDiagramEngDoc::ConstructConstantBlock()
{
    // NOTE
    // CConstantBlock : public CBlock
    // CBlock contains a m_BlockShape obj. of type CBlockShape
    // Hence rge. constructor args for CConstantBlock and CBlock.
    CPoint block_posn;
    //AfxMessageBox("\n CDiagramEngDoc::ConstructConstantBlock()\n",
    // MB_OK, 0);
    // Constructor args. for CBlock
    block_posn.x = 1;
    block_posn.y = 1;
    // AssignBlockPosition(block_posn);
    // Constructor args. for CBlockShape
    EBlockShape e_block_shape = e_rectangle;
    // Construct a new constant block
    //CBlock *p_block = new CConstantBlock();
    CBlock *p_block = new CConstantBlock(&GetSystemModel(), block_posn,
    e_block_shape);
    // Add the new block to the system model block list.
    GetSystemModel().GetBlockList().push_back(p_block);
}
```

# 3.3.1.3 Class CBlock

Edit the original CBlock() constructor and comment out the Port construction, as this will be done elsewhere, to leave only initialization of the following arguments: “m_strBlockName” and “m_pSubSystemModel”. The developer will notice that “block_name”, used in the original Win32 Console application code, is changed to “m_strBlockName”, i.e. the declaration “char *block_name” is now “CString m_strBlockName”. The deletion of the “block_name” character array in the destructor can now also be removed. In addition, make the following changes:

+   1. Remove the “double block_position [2]” member declaration in the CBlock class, and replace this with “CPoint m_ptBlockPosition” by adding a new private member variable.
+   2. Remove the “double geometry [3]” member variable statement in the CBlockShape class, and replace this with two new member variables: “double m_dBlockWidth” and “EBlockDirection m_eBlockDirection”. Modify the “Block.h” header file and change “EDirection” to “EBlockDirection” for clarity, as shown in the following.