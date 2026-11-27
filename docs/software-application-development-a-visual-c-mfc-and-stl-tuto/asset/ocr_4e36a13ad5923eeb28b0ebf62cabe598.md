| Object group and block | Property | Setting | Icon |
| :--- | :--- | :--- | :--- |
| Continuous/Derivative Block | ID | ID_BLOCK_CTS_DERIVATIVE | [icon] |
| | Prompts | Continuous blocks: Derivative Block<br>Derivative Block | |
| Continuous/Integrator Block | ID | ID_BLOCK_CTS_INTEGRATOR | [icon] |
| | Prompts | Continuous blocks: Integrator Block<br>Integrator Block | |
| Continuous/TransferFn Block | ID | ID_BLOCK_CTS_TRANSFERN | [icon] |
| | Prompts | Continuous blocks: TransferF Block<br>TransferFn Block | |
| Math Operations/Divide Block | ID | ID_BLOCK_MATHOPS_DIVIDE | [icon] |
| | Prompts | Math operations blocks: Divide Block<br>Divide Block | |
| Math Operations/Gain Block | ID | ID_BLOCK_MATHOPS_GAIN | [icon] |
| | Prompts | Math operations blocks: Gain Block<br>Gain Block | |
| Math Operations/Sum Block | ID | ID_BLOCK_MATHOPS_SUM | [icon] |
| | Prompts | Math operations blocks: Sum Block<br>Sum Block | |
| Sink/Output Block | ID | ID_BLOCK_SINK_OUTPUT | [icon] |
| | Prompts | Sink blocks: Output Block<br>Output Block | |
| Sink/SubsystemOut Block | ID | ID_BLOCK_SUBSYS_SUBSYSOUT | [icon] |
| | Prompts | Sink blocks: SubsystemOut Block<br>SubsystemOut Block | |
| Source/Constant Block | ID | ID_BLOCK_SOURCE_CONST | [icon] |
| | Prompts | Source blocks: Constant Block<br>Constant Block | |
| Source/LinearFn Block | ID | ID_BLOCK_SOURCE_LINEARFN | [icon] |
| | Prompts | Source blocks: LinearF Block<br>LinearFn Block | |
| Source/SignalGenerator Block | ID | ID_BLOCK_SOURCE_SIGNALGEN | [icon] |
| | Prompts | Source blocks: SignalGenerator Block<br>SignalGenerator Block | |
| Source/SubsystemIn Block | ID | ID_BLOCK_SUBSYS_SUBSYSIN | [icon] |
| | Prompts | Source blocks: SubsystemIn Block<br>SubsystemIn Block | |
| Subsystem/Subsystem Block | ID | ID_BLOCK_SUBSYS_SUBSYS | [icon] |
| | Prompts | Subsystem blocks: Subsystem Block<br>Subsystem Block | |

+   3. Draw icons on the toolbar to represent the block-based functionality as shown in Table 2.6, which will also be made available by clicking on the corresponding blocks of a to-be-added block library dialog window and later a block library Tree View directory.

+   4. Invoke the properties dialog and enter the ID and prompts for the buttons representing the blocks.

+   5. Place separators on the toolbar where desired and check to see that they appear upon application execution.

# 2.5.3 ATTACHING THE TOOLBARS TO THE APPLICATION FRAME

Now that the properties of both the Common Operations and Common Blocks toolbars have been assigned, the toolbars need to be created and docked to the application Main window frame. The following instructions indicate how this is performed and follow (in part) those provided by Chapman, in particular, Listing 12.1 of Ref. [2].

+   1. Add a protected member variable of type CToolBar to the CMainFrame class to hold the Common Operations toolbar, named “m_wndTBCommonOps”.

+   2. Add a protected member variable of type CToolBar, to the CMainFrame class to hold the Common Blocks toolbar with name, “m_wndTBCommonBlocks”.