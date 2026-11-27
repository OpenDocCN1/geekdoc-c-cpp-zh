![](bbox=[0.106, 0.086, 0.893, 0.358])

# FIGURE 7.3 Automatic block placement: (a) blocks added to system model, (b) two blocks deleted, (c) a constant block added (earliest available position), and (d) an output block added (second available position).

```
void CDiagramEngDoc::AssignBlockPosition(CPoint &block_posn)
{
int i;
int large_no_of_blocks = 500;
int n_blocks;
int n_blks_in_row = 10;
int posn_found = 0;
int too_close = 0;
double dist = 0.0;
double dist_crit;
double height = 2.0*m_dDeltaLength;
double width = 2.0*m_dDeltaLength;
double left_spacing = 0.2*width;
double blk_spacing = 0.2*width;
double top_spacing = 0.2*width;
//static int n_blks_static = 0;
CPoint blk_posn;
CPoint trial_blk_posn;
List<CBlock*> :: iterator it_blk;
CString sMsg; // main msg string
UINT nType = MB_OK; // style of msg. box
UINT nIDhelp = 0; // help context ID for the msg.

//sMsg.Format ("\n CDiagramEngDoc::AssignBlockPosition(), i = %d\n", i);
//AfxMessageBox(sMsg, nType, nIDhelp);

// -- ASSIGN POSITION IN THE NEXT ROW/COL POSN.
//n_blocks = GetSystemModel().GetBlockList().size();
//n_blocks = n_blks_static;
n_blks_static++;

block_posn.x = left_spacing + (n_blocks%n_blks_in_row)*(width +
blk_spacing) + 0.5*width; // CofM of block at width*0.5
```