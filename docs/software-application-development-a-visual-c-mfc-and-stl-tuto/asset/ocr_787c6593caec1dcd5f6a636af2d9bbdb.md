```
case eIntegratorBlock:
    ConstructIntegratorBlock();
    break;
case eLinearFnBlock:
    ConstructLinearFnBlock();
    break;
case eOutputBlock:
    ConstructOutputBlock();
    break;
case eSignalGenBlock:
    ConstructSignalGeneratorBlock();
    break;
case eSubsysBlock:
    ConstructSubsystemBlock();
    break;
case eSubsysInBlock:
    ConstructSubsystemInBlock();
    break;
case eSubsysOutBlock:
    ConstructSubsystemOutBlock();
    break;
case eSumBlock:
    ConstructSumBlock();
    break;
case eTransferFnBlock:
    ConstructTransferFnBlock();
    break;
default:
    // Inform user of switch default
    sMsg.Format( "\n CDiagramEngDoc::ConstructBlock() : switch
default.\n" );
    AfxMessageBox( sMsg, nType, nIDHelp );
    break;
}
SetModifiedFlag( TRUE ); // prompt the user to save after adding a
block to the system model
CheckSystemModel(); // check the syste model
UpdateAllViews( NULL ); // this fn calls OnDraw to redraw the
system model.
return 0; // return int for error checking
```

# 3.5.3.11 Check Construction of System Model

Now after all blocks are constructed, the system model is checked with the call to CDiagramEngDoc::CheckSystemModel() from within the CDiagramEngDoc::ConstructBlock() function (after the switch statement). Figure 3.4 shows the CheckSystemModel()-based message box dialog confirming correct block construction: the blocks are displayed in the order of their appearance on the Common Blocks toolbar.