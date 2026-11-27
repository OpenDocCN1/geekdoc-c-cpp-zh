![](bbox=[0.206, 0.083, 0.796, 0.238])

FIGURE 13.2 Child frame window showing the applicable menu items, toolbars, and an empty palette.

TABLE 13.13 Context Menu Items, Intended Action, and Developmental Status

| Context | Action | Developmental Status |
|---|---|---|
| Delete Item | Deletes the selection | Works: OnDeleteItem() |
| Insert Bend Point | Inserts a bend point upon connection object | Works: OnInsertBendPoint() |
| Set Properties | Invokes a dialog window to set properties for the selection | No functionality at present |

# 13.3 TOOLBARS

The existing toolbars are (1) the Main Frame toolbar (IDR_MAINFRAME), which presents general actions that may be found under the File, Edit, and Help menus; (2) the Common Operations toolbar (IDR_TB_COMMON_OPS), which provides common operations that may be found under the existing menus (see Figure 13.3); and (3) the Common Blocks toolbar (IDR_TB_COMMON_BLOCKS), which allows the user to easily add diagram blocks to the model. The Tables 13.14 through 13.16 list the functionality that should be associated with the existing toolbar buttons; this behavior is also available from the equivalent menu entries where appropriate.

# 13.3.1 MAIN FRAME TOOLBAR

The Main Frame toolbar buttons are shown in Table 13.14: the Cut, Copy, and Paste operations have not yet been implemented and the Print operation works but requires improvement (as indicated).

![](bbox=[0.186, 0.753, 0.812, 0.888])

FIGURE 13.3 Three current toolbars of the DiagramEng application found directly beneath the Format menu: (1) Main Frame, (2) Common Operations, and (3) Common Blocks (top down).