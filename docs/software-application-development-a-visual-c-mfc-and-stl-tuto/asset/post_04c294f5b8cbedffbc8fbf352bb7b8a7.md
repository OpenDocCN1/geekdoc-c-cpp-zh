
```cpp
// has now been set to that of its PARENT
(primary) connection.
connections_from_bend_pt_list.erase(it_con_bend_pt);
ref_from_port_flag = 1; // m_pRefFromPort has
now been set.
break; // break from it_pt (bend pts of
primary connections)
}
}// end for it_pt
if(ref_from_port_flag == 1)
{
break; // break from it_con (primary connections)
}// end for it_con
// If a ref-from-port was assigned to a secondary connection
emanating from a bend pt., then this connection
// was erased (as above), so set the starting pt. of iteration to
the beginning of the now newly reduced list.
if(ref_from_port_flag == 1)
{
it_con_bend_pt = connections_from_bend_pt_list.begin();
}
else // else increment the iterator of the
connections_from_bend_pt_list.
{
it_con_bend_pt++;
}
}// end while
}
```

Initially a list is formed, named "connections_from_bend_pt_list", of the secondary connections that emanate from other connection objects' bend points. The main while loop then iterates through this list, and when the "reference-from port" of a secondary connection is set, this connection is removed from the list, reducing its size.

The first for loop iterates through the list of connections in the model, and the second for loop iterates over the connection's bend points. The if clause then determines whether a secondary connection end point is attached to the bend point by comparing their Cartesian coordinates, and if connected, the "m_pRefFromPort" of the primary connection is obtained and assigned to that of the secondary connection. Once set, the secondary connection is removed from the list being searched, and the search then restarts from the beginning of the now newly reduced list.

The result of this is that, from the perspective of the calling environment, i.e., from DetermineModelFeedbackLoops(), the reference-from ports of all the connections are correctly set, and the block connectivity matrix can be properly constructed.

## 19.5.1.3 Assign Block Connectivity Matrix Values

The function DetermineModelFeedbackLoops() calls AssignBlockConnectivityMatrixValues() passing in the addresses of the "from_block" and "to_block"; the former is the block from whose output port a connection exits, and the latter is the block to whose input port the connection enters. Add a public member function to the CSystemModel class with the prototype, void CSystemModel::AssignBlockConnectivityMatrixValues(CBlock *from_block, CBlock *to_block, int **BlockConMatrix), and edit it as shown.

```cpp
void CSystemModel::AssignBlockConnectivityMatrixValues(CBlock *from_block,
CBlock *to_block, int **BlockConMatrix)
{
    int i = 0; // row index: "from" block
    int j = 0; // col index: "to" block
    list<CBlock*>::iterator it_blk;
    list<CBlock*> &blk_list = GetBlockList();

    // Obtain the row index, i.e. the "from" block
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        if(from_block == (*it_blk))
        {
            break;
        }
        i++; // increment the i-th "from" block row index
    }

    // Obtain the column index, i.e. the "to" block
    for(it_blk = blk_list.begin(); it_blk != blk_list.end(); it_blk++)
    {
        if(to_block == (*it_blk))
        {
            break;
        }
        j++; // increment the j-th "to" block col index
    }

    // The connection from the "from" block to the "to" block is denoted
    // by unity.
    BlockConMatrix[i][j] = 1;
}
```

The model's block list is iterated over, and if the "from_block" is the current block, then the loop is exited and the index used to denote the row of the block connectivity matrix. Similarly, if the "to_block" is the current block, then the index is used to denote the column of the matrix. A connection between the blocks is denoted by a "1," and "0" otherwise. The developer will notice that the numbers representing the model blocks are based on the order in which the blocks were added to the model's block list, i.e., the order in which they were placed on the palette by the user (later a reordering of blocks will be performed, but the logic to find the connectivity matrix is still applicable).

## 19.5.1.4 Determine Loops from Connectivity Matrix

The final function to be called from DetermineModelFeedbackLoops(), which calls DetermineInitialNodeVector(), to obtain the vector of starting source node(s), and BuildTour(), which finds tours in the connectivity matrix that end in loop-repeated block denoting a feedback loop, or at an Output block. Add a public member function to the CSystemModel class with the prototype, void CSystemModel::DetermineLoopsFromConnectivityMatrix(int **A, int nrows, int ncols), and edit it as shown.

```cpp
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
    {
    BuildTour(A, nrows, ncols, node_vec, n_nodes, tour_vec);
    }
// MEMORY DELETE
delete [] node_vec;
delete [] tour_vec;
return;
}
```

## 19.5.2 DETERMINING LOOPS FROM THE CONNECTIVITY MATRIX

The functions that are required by and related to DetermineLoopsFromConnectivityMatrix(), as listed in the previous section, are now introduced to the project.

### 19.5.2.1 Determine Initial Node Vector

The initial node vector is that vector that contains the source nodes from which tours through the connectivity matrix begin. The DetermineInitialNodeVector() function takes as arguments the connectivity matrix, its dimensions, the node vector, "node_vec", and the number of source nodes, "n_nodes". Add a public member function to the CSystemModel class with the prototype, int CSystemModel::DetermineInitialNodeVector(int **A, int nrows, int ncols, int *node_vec, int &n_nodes), and edit the function as shown in the following

```cpp
int CSystemModel::DetermineInitialNodeVector(int **A, int nrows, int
ncols, int *node_vec, int &n_nodes)
{
    int i;
    int j;
    int offset = 0;     // node_vec offset
    int col_sum = 0;    // sum of col elements

    // A node on row i, is connected to a node on col j.
    // So if there is a col of zeros, then that col number represents a
    // source node.
    // since no node is connected to it in the forward-direction sense.

    // Assign initial negative values
    for(i=0; i<ncols; i++)
    {
        node_vec[i] = -1;
    }

    // Iterate across the cols and down the rows
    for(j=0; j<ncols; j++)
    {
        col_sum = 0;
        for(i=0; i<nrows; i++)
        {
            col_sum = col_sum + A[i][j];    // col sum
        }
        if(col_sum == 0)
        {
            node_vec[offset] = j;   // place source node in node_vec
            offset++;
        }
    }
}
```
