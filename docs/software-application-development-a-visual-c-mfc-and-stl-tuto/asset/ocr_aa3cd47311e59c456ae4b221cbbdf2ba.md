| Common Blocks Toolbar Button | Block Type | Action | Developmental Status |
|---|---|---|---|
| Derivative Block | Continuous | Inserts Derivative Block | Works |
| Integrator Block | Continuous | Inserts Integrator Block | Works |
| TransferFn Block | Continuous | Inserts TransferFn Block | Works |
| Divide Block | Math Operations | Inserts Divide Block | Works |
| Gain Block | Math Operations | Inserts Gain Block | Works |
| Sum Block | Math Operations | Inserts Sum Block | Works |
| Output Block | Sink | Inserts Output Block | Works |
| Constant Block | Source | Inserts Constant Block | Works |
| LinearFn Block | Source | Inserts LinearFn Block | Works |
| Signal Generator Block | Source | Inserts SignalGenerator Block | Works |
| Subsystem Block | Subsystem | Inserts Subsystem Block | Works |
| SubsystemIn Block | Subsystem/Source | Inserts SubsystemIn Block | Works |
| SubsystemOut Block | Subsystem/Sink | Inserts SubsystemOut Block | Works |

No menu item duplicates are available.

# 13.3.3 COMMON BLOCKS TOOLBAR

The Common Blocks toolbar (IDR_TB_COMMON_BLOCKS) buttons allow the user to efficiently add blocks to the diagram model; their actions and developmental status are listed in Table 13.16. No menu entries are provided for the block insertion operations since the use of menus is more cumbersome than buttons. Blocks may also be added using the block directory Tree View control (Figure 13.4a), which is a directory-based block listing, or a Block Library Dialog dialog window (Figure 13.4b).

# 13.4 FUNCTIONALITY TO BE ADDED

The listing of the aforementioned menu items and toolbar button-related event-handler functions clearly shows all the intended desired functionality and allows the engineer to determine the most important items that need to be further developed, in order that the software application can function in a basic form and can demonstrate the potential of the underlying concept toward possible future extension. Here, only the absolutely essential functionality is pursued to allow the user to perform model building, computation, and data serialization, where the remaining nonessential elements can be deferred until later stage, with the intent to complete all the operations listed in the previous two sections. Tables 13.17 through 13.19 list the menu items that should be developed, their actions, and the desired results of the development; here, the Child frame-based menu items, Context menu-based items, and toolbar button-based functions require initial development, where the Main frame-based entries may chain up to the Child frame-based functionality as appropriate.

# 13.4.1 CHILD FRAME-BASED MENU ITEMS

The Child frame-based menu items that are essential are listed in Table 13.17. The File menu items, Open, Close, Save, Save As, and Exit, will all be implemented in Chapter 25 toward the end of the