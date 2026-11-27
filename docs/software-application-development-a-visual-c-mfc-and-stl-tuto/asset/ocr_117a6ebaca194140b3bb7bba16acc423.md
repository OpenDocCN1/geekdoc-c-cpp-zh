```
// If the node has no children, then it's a leaf node.
if(handle_2 == NULL)
{
    // -- Get the item's text string
    item_text = m_TreeCtrl.GetItemText(handle_1);
    // Print the item's text string.
    //sMsg1.Format("\n CTreeDialog::OnDblclkTreeDlgTree(), name = "%s", item_text);
    //sMsg += sMsg1;
    //AfxMessageBox(sMsg, nType, nIDHelp);
    // -- GET A PTR TO THE DOC, i.e. pDoc.
    // This can be done calling CDiagramEngView::GetDocument().
    // However, from within the Dlg class, in the absence of a View
    // obj., a global fn is rdg that returns pDoc.
    // This global fn header is declared in DiagramEngDoc.h and
    // defined in DiagramEngDoc.cpp
    pDoc = GetDocumentGlobalFn();
    // -- SET THE BLOCK ENUMERATED TYPE based on the "item_text"
    // CString value.
    // -- CONTINUOUS BLOCKS
    if(item_text == "DerivativeBlock")
    {
        e_block_type = eDerivativeBlock;
    }
    else if(item_text == "IntegratorBlock")
    {
        e_block_type = eIntegratorBlock;
    }
    else if(item_text == "TransferFnBlock")
    {
        e_block_type = eTransferFnBlock;
    }
    // -- MATH OPS BLOCKS
    else if(item_text == "DivideBlock")
    {
        e_block_type = eDivideBlock;
    }
    else if(item_text == "GainBlock")
    {
        e_block_type = eGainBlock;
    }
    else if(item_text == "SumBlock")
    {
        e_block_type = eSumBlock;
    }
    // -- SINK BLOCKS
    else if(item_text == "OutputBlock")
    {
        e_block_type = eOutputBlock;
    }
    // -- SOURCE BLOCKS
    else if(item_text == "ConstantBlock")
```