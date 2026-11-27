
CBlockShape::CBlockShape(void)
{
	m_eBlockDirection = e_right; // default direction is to the right.
	m_dBlockWidth = (GetDocumentGlobalFn()->GetDeltaLength())*2.0;
	m_dBlockHeight = m_dBlockWidth;
}

The developer will have noticed the call to set the block shape type in the CBlock() constructor given earlier. Hence, add a public member function to the CBlockShape class with the prototype, void CBlockShape::SetBlockShapeType(EBlockShape e_blk_shape), and edit it as shown.

```cpp
void CBlockShape::SetBlockShapeType(EBlockShape e_blk_shape)
{
	m_eBlockShape = e_blk_shape;
}
```

Now add a new constructor function to the CConstantBlock class with prototype, CConstantBlock::CConstantBlock(CSystemModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape), and member initialization: CBlock(pParentSystemModel, blk_posn, e_blk_shape), as shown in the following code (the constructor has an empty body for now).

```cpp
CConstantBlock::CConstantBlock(CSystemModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape):
	CBlock(pParentSystemModel, blk_posn, e_blk_shape)
{
	// empty for now
}
```

For completeness, add a public constant accessor method to the CBlock class to retrieve a pointer to the parent system model to which the block belongs, with the following prototype: CSystemModel *CBlock::GetParentSystemModel(void) const. Edit the code as shown in the following. This function is not used until later in the project, but it is useful to keep in mind that a block can "know" its parent system model.

```cpp
CSystemModel* CBlock::GetParentSystemModel() const
{
	// Return the parent system model that contains the list of blocks
	// and connections
	return m_pParentSystemModel;
}
```

Finally, a new Constant block can be constructed from within the CDiagramEngDoc::ConstructConstantBlock() function as introduced earlier, by the line:

```cpp
CBlock *pBlock = new CConstantBlock(&GetSystemModel(), block_posn, e_block_shape);
```

## 3.3.3 Add A Constructed Block to the Block List

Now that the Constant block has been constructed, it needs to be added to the system model's block list in the ConstructConstantBlock() function, by using two function calls: GetSystemModel() followed by GetBlockList().

Hence, add a public member function to the CDiagramEngDoc class to get the contained system model object with prototype, CSystemModel &CDiagramEngDoc::GetSystemModel(void). Note that a reference-to-CSystemModel is being returned and make sure the header file has the appropriate reference (&) notation. Edit the code as shown in the following.

```cpp
CSystemModel &CDiagramEngDoc::GetSystemModel()
{
    return m_SystemModel;
}
```

Now add a public member function to the CSystemModel class to get the contained block list, with prototype, list<CBlock*> &GetBlockList(void), and edit the code as shown in the following. The ClassWizard indicates that “Template declarations or definitions cannot be added”, so use “int &” as the return type, then manually change the source and header files to have the following definition: list<CBlock*> &GetBlockList(void)

```cpp
list<CBlock*>& CSystemModel::GetBlockList()
{
    return m_listBlock;
}
```

Now these two functions may be successively called to retrieve the system model and then the model’s block list, before adding the block to the end of the list, as shown in bold in the following code.

```cpp
void CDiagramEngDoc::ConstructConstantBlock()
{
    // NOTE
    // CConstantBlock : public CBlock
    // CBlock contains a m_BlockShape obj. of type CBlockShape
    // Hence require. constructor args for CConstantBlock and CBlock.
    CPoint block_posn;
    //AfxMessageBox("\n CDiagramEngDoc::ConstructConstantBlock()\n",
    //    MB_OK, 0);
    // Constructor args. for CBlock
    AssignBlockPosition(block_posn);
    // Constructor args. for CBlockShape
    EBlockShape e_block_shape = e_rectangle;
    // Construct a new constant block
    //CBlock rp_block = new CConstantBlock();
    CBlock rp_block = new CConstantBlock();
    CBlock rp_block = new CConstantBlock(&GetSystemModel(), block_posn,
    e_block_shape);
    // Add the new block to the system model block list.
    GetSystemModel().GetBlockList().push_back(p_block);
}
```

Build and run the project: there will likely be a bug on program termination. Hence, do the following:

- Make the CBlock() destructor virtual, i.e. write virtual ~CBlock(); in the “Block.h” file, as upon destruction, a derived block object, e.g., CConstantBlock is being destroyed, not a CBlock object.
- Check the original ~CBlock() destructor, and make sure that what is being destroyed was actually constructed in the newly created CBlock(CSystemModel *pParentSystemModel, CPoint blk_posn, EBlockShape e_blk_shape) constructor taking three arguments. If something was omitted, then add all things that were constructed in the original CBlock() constructor to the new constructor taking three arguments (this was indicated earlier and should not actually be a problem here).

Now upon running the code, there should be no erroneous operation, but the object construction needs to be checked to be certain.

## 3.3.4 CHECK OBJECT CONSTRUCTION

A function now needs to be written to check that all constructed objects were done so properly, and this should be reported in a simple message box (for now). Hence, add a new public member function to the CDiagramEngDoc class with the prototype, void CDiagramEngDoc::CheckSystemModel(void), and edit the code as follows.

```cpp
void CDiagramEngDoc::CheckSystemModel()
{
 int n_in_ports = 0;
 int n_out_ports = 0;

 // -- Message box vars.
 CString sMsg; // main msg string
 CString sMsgTemp; // temp msg string
 UINT nType = MB_OK; // style of msg. box
 UINT nIDHelp = 0; // help context ID for the msg.

 sMsgTemp.Format( "\n CDiagramEngDoc::CheckSystemModel()\n" );
 sMsg += sMsgTemp;

 // -- Block list vars.
 list<CBlock*> blk_list; // iterator for list of CBlock-ptrs
 list<CBlock*>::iterator it_blk; // iterator for list of CBlock-ptrs

 blk_list = GetSystemModel().GetBlockList();

 // -- Check Block List
 for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
 {
 sMsgTemp.Format( "%s:", (*it_blk)->GetBlockName() );
 sMsg += sMsgTemp;

 // Get the vectors of input and output ports and determine their
 // sizes.
 //n_in_ports = (*it_blk)->GetVectorOfInputPorts().size();
 //n_out_ports = (*it_blk)->GetVectorOfOutputPorts().size();

 //sMsgTemp.Format( " n_in_ports = %d, n_out_ports = %d\n",
 // n_in_ports, n_out_ports);
 //sMsg += sMsgTemp;
 }

 AfxMessageBox( sMsg, nType, nIDHelp );
}
```

The developer will notice the call to GetBlockName() given earlier. Hence, change the CBlock member function with prototype, char *CBlock::GetName(void), to the constant member function with prototype, CString CBlock::GetName(void) const, to make it clear that it is the block name, "m_strBlockName" of type CString, that is being retrieved. For completeness, add a new public member function to the CBlock class with the prototype, void CBlock::SetBlockName(CString blk_name), and set the CBlock member variable "m_strBlockName" to the incoming argument as follows.

```cpp
void CBlock::SetBlockName(CString blk_name)
{
    m_strBlockName = blk_name;
}
```

Now, in the CConstantBlock() constructor, call SetBlockName ("constant_block") in the body of the code: this sets the name of the CConstantBlock object to "constant_block", so identification of it in the block list is possible.

```cpp
CConstantBlock::CConstantBlock(CSystemModel *pParentSystemModel, CPoint blk_pos, EBlockShape e_blk_shape)
:
CBlock(pParentSystemModel, blk_pos, e_blk_shape)
{
    SetBlockName("constant_block");
}
```

Now upon repeated selection of the Constant Block button on the Common Blocks toolbar, additional CConstantBlock objects will be added to the block list. This will then be evident through the message box output displayed by the CheckSystemModel() function.

In addition, make the function call to CDiagramEngDoc::CheckSystemModel() from within the CDiagramEngDoc::ConstructBlock(), directly after the switch statement: this reduces the need to place the CheckSystemModel() function in every individual block construction function.

Finally, add the statement SetModifiedFlag(TRUE) just after the switch statement in the CDiagramEngDoc::ConstructBlock() function: this causes the document to be marked as having been modified and prompts the user to save the document upon closing or exiting the application. This will be discussed in more depth in Chapter 25.

## 3.4 DRAWING OF PRIMITIVE BLOCK SHAPES

The drawing of blocks stored in the block list involves several steps: (1) general drawing functionality, (2) drawing an ellipse block, (3) drawing a rectangle block, (4) drawing a triangle block, (5) automatic assignment of block position, (6) construction of a Gain block, and (7) construction of a Sum block. The construction of a rectangular Constant block was already performed in the previous section.

### 3.4.1 GENERAL DRAWING FUNCTIONALITY

The general drawing functionality to be provided here involves augmenting the CDiagramEngView::OnDraw() method, adding a DrawSystemModel() method to the CSystemModel class and adding a DrawBlock() method to the CBlock class.

Edit the CDiagramEngView::OnDraw() function to retrieve the system model using GetSystemModel() and then draw the system model by calling DrawSystemModel() as shown in bold in the following:

```cpp
void CDiagramEngView::OnDraw(CDC* pDC)
{
    CDiagramEngDoc* pDoc = GetDocument();
    ASSERT_VALID(pDoc);
    // TODO: add draw code for native data here
    // Draw the system model
    pDoc->GetSystemModel().DrawSystemModel(pDC);
}
```
