Model::DetermineLoopsFromConnectivityMatrix(int **A, int nrows, int ncols), and edit it as shown.

```
void CSystemModel::DetermineLoopsFromConnectivityMatrix(int **A, int
nrows, int ncols)
{
    int i;
    int n_nodes; // index of i-th column of vector
    // number of initial nodes in node_vec,
    i.e., source nodes only, NOT ALL NODES.
    int source_flag; // flag indicating the presence of source
    nodes
    int *node_vec = NULL; // node vector that contains only the source
    node(s)
    int **tour_vec = NULL; // vec that holds node-to-node tours, of size
    total number of nodes = ncols.
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.
    // MEMORY ALLOC
    node_vec = new int[ncols]; // allocate enough space for all nodes,
    but only emplace source nodes.
    tour_vec = new int[ncols]; // allocate enough space for all nodes,
    since max tour length contains all nodes
    // Get the initial vector of source blocks/nodes
    source_flag = DetermineInitialNodeVector(A, nrows, ncols, node_vec,
    n_nodes);
    if(source_flag == -1)
    {
    sMsgTemp.Format("\n DetermineLoopsFromConnectivityMatrix(),
    node_vec error.\n");
    sMsg+=sMsgTemp;
    sMsgTemp.Format("\n No source nodes found: source_flag = %d\n",
    source_flag);
    sMsg+=sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDhelp);
    }
    else if(source_flag == 0)
    {
    PrintVector(node_vec, ncols);
    }
    // Setup the initial tour vector by assigning unique initial negative
    // values to the tour vector entries
    // for(i=0; i<ncols; i++)
    {
    tour_vec[i] = -(i+1);
    }
    PrintVector(tour_vec, ncols);
    // Construct node-arc tours
    if(source_flag == 0)
```