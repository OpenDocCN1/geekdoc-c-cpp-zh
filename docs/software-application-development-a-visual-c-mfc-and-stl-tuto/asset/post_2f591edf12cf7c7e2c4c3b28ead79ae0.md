
At the end of the while loop, if a tour was found, the tour vector, “tour_vec”, is set to be the (original) incoming tour vector, “in_tour_vec”, since the sequence of nodes up to, but not beyond, the branch point needs to be reestablished for subsequent tours emanating from the branch point.

Finally, in the SaveTourVector() function, the number of tours that an Output block (“m_nInSourceOutputTours”) or at a loop-repeated node (“m_nInSourceLoopTours”) signifying a feedback loop is incremented.

The reader is encouraged to experiment with the aforementioned Win32 Console Application, NodeArcConnectivity, and view all the print statements indicating the progressive building of tours that exist in the sample model. In addition, the developer may like to use the debugger to step through the functions observing the changing program state (see Appendix D on how to use the debugger).

## 19.5.2.3 Find Current Tour Position

The FindCurrentTourPosition() function simply iterates through the tour vector to find the first negative, non-node-filled entry, since originally all entries are uniquely negative numbers. The new, to-be-entered, nonnegative node/block number will then be placed at this location in the tour vector, “tour_vec”. Hence, add a public member function to the CSystemModel class with the prototype, int CSystemModel::FindCurrentTourPosition(int *tour_vec, int ncols), and edit it as shown.

```cpp
int CSystemModel::FindCurrentTourPosition(int *tour_vec, int ncols)
{
    int i;

    // Iterate through the vector to find the first negative, non-node-
    // filled, entry.
    for(i=0; i<ncols; i++)
    {
        if(tour_vec[i] < 0)
        {
            return i;
        }
    }

    // If no -ve value found then return the size of the array “ncols”
    return ncols;
}
```

## 19.5.2.4 Find Branch Nodes

The branch node vector is a vector of nodes to which signal flow may branch from the current node. That is, it is a vector of the column numbers representing blocks of the block connectivity matrix for which there exists a “1” on the current row. The example of a connectivity matrix provided earlier shows branching from C2, D3, and F5. Add a public member function to the CSystemModel class with the prototype, void CSystemModel::FindBranchNodes(int **A, int i, int ncols, int *branch_node_vec, int *n_branch_nodes), and edit it as shown.

```cpp
int CSystemModel::FindBranchNodes(int **A, int i, int ncols, int
    *branch_node_vec, int *n_branch_nodes)
{
    int j; // col index
    int cnt = 0; // branch_node_vec[] offset index

    // Negate the branch_node_vec
    for(j=0; j<ncols; j++)
    {
        branch_node_vec[j] = -1;
    }
    // Iterate over the cols of A for the current row (i), recording
    // those with ones (1), indicating node connections.
    for (j=0; j<ncols; j++)
    {
        if (A[i][j] == 1)
        {
            branch_node_vec[cnt] = j;
            cnt++;
        }
    }
    n_branch_nodes = cnt; // update the number of connecting/branch nodes
    return 0;
}
```

## 19.5.2.5 Number of Ones on Matrix Row

The number of branch nodes, “n_branch_nodes”, is first obtained in BuildTour() by a call to NumberOfOnesOnMatrixRow(), where the number of “1” entries on a particular row of the block connectivity matrix is returned: this specifies the number of branches from the block represented by the row number of the matrix. Hence, add a public member function to the CSystemModel class with the prototype, int CSystemModel::NumberOfOnesOnMatrixRow(int **A, int row, int ncols), and edit it as shown.

```cpp
int CSystemModel::NumberOfOnesOnMatrixRow(int **A, int row, int ncols)
{
   int j;
   int n_ones = 0;
   // Count the number of ones on the partic. row.
   for (j=0; j<ncols; j++)
   {
      if (A[row][j] == 1)
      {
         n_ones++;
      }
   }
   return n_ones;
}
```

## 19.5.2.6 Check Repeated Entries

The BuildTour() function builds tours that may end either at an Output block or in a feedback loop, where a previous block recorded in the tour vector, “tour_vec”, is revisited: this results in their being more than one occurrence of the block number in the vector. Hence, the CheckRepeatedEntries() function checks for repeated block numbers and returns the number of repeated entries in the vector. Add a public member function to the CSystemModel class with the prototype, int CSystemModel::CheckRepeatedEntries(int *tour_vec, int ncols), and edit it as shown.

```cpp
int CSystemModel::CheckRepeatedEntries(int *tour_vec, int ncols)
{
   int i;
   int j;
   int n_repeats = 0;
   // Check tour vector for repeated entries (implying a loop)
   for(i=0; i<(ncols-1); i++)
   {
       for(j=(i+1); j<ncols; j++)
       {
           if(tour_vec[j] == tour_vec[i])
           {
               n_repeats++;
           }
       }
   }
   return n_repeats;
}
```

## 19.5.2.7 Reset Tour Vector

The ResetTourVector(), as described earlier, simply writes the values of the incoming tour vector, “in_tour_vec”, into the current tour vector, “tour_vec”, to reestablish the original tour vector up to a branch point, where different tours would result. Hence, add a public member function to the CSystemModel class with the prototype, void CSystemModel::ResetTourVector(int *tour_vec, int *in_tour_vec, int ncols), and edit it as shown.

```cpp
void CSystemModel::ResetTourVector(int *tour_vec, int *in_tour_vec,
                                   int ncols)
{
    int j;

    // Reassign in_tour_vec to tour_vec
    for(j=0; j<ncols; j++)
    {
        tour_vec[j] = in_tour_vec[j];
    }
}
```

## 19.5.2.8 Save Tour Vector

At present, in the BuildTour() function, when a tour ends, either at an Output block or due to a feedback loop, a call to SaveTourVector() is made with the intention of saving the tour vector “tour_vec”. However, at present, this is a placeholder function since a record of the tours is not required as yet, but rather only the number of tours that end at either an Output block (“m_nInSourceOutputTours”) or a loop-repeated node (feedback loop) (“m_nInSourceLoopTours”) needs to be recorded.

Hence, add a public member function to the CSystemModel class with the prototype: void CSystemModel::SaveTourVector(int *tour_vec, int ncols). Edit the function as shown in the following, noting that actual tour saving will be performed at a later stage in the project, but for now, only the manner in which the tour is ended is reported (either at an Output block or a feedback loop), the number of tours is incremented, and the “tour_vec” is printed using an integer form of the PrintVector() function.

```cpp
void CSystemModel::SaveTourVector(int *tour_vec, int ncols)
{
    int n_repeats = 0;     // number of repeated entries
    //static int n_tours = 0;  // number of tours
    CString sMsg; // string to be displayed
    CString sMsgTemp; // temp msg.
    UINT nType = MB_OK; // style of msg. box
    UINT nIDhelp = 0; // help context ID for the msg.
    // Record the number of unique tours
    //nTours++;
    // Check tour vector for repeated entries (implying a node-to-node
    // loop)
    n_repeats = CheckRepeatedEntries(tour_vec, ncols);
    // Notify method of tour termination
    sMsgTemp.Format("\n SaveTourVector\n");
    sMsg += sMsgTemp;
    if (n_repeats == 0)
    {
        m_inSourceOutputTours++;
        sMsgTemp.Format(" tour_vec that would be saved (output block):\n");
    }
    else if (n_repeats > 0)
    {
        m_inSourceLoopTours++; // record the number of source-to-loop tours
        sMsgTemp.Format(" tour_vec that would be saved (loop):\n");
    }
    sMsg += sMsgTemp;
    AfxMessageBox(sMsg, nType, nIDhelp);
    PrintVector(tour_vec, ncols);
    return;
}
```

## 19.5.2.9 Print Integer Matrix

In the DetermineModelFeedbackLoops() function, there is a call to int PrintMatrix(int **M, int nrows, int ncols). This version differs to that introduced in the section concerning the conversion of strings to double values, whose prototype was int PrintMatrix(double **M, int nrows, int ncols). Add a new global function prototype for the PrintMatrix() function to the "DiagramEngDoc.h" header file, beneath the existing double version as shown in bold, ie., int PrintMatrix(int **M, int nrows, int ncols);

```cpp
// Global Functions
CDiagramEngDoc* GetDocumentGlobalFn(void);
double **ConvertStringToDouble(CString string, int &nrows, int &ncols);
char *StripInputString(char *input_str);
int DetermineDataDimsByStrptr(char *in_str, int &nrows, int &ncols,
int &max_row_length);
int DetermineDataDimsByStrok(char *in_str, int &nrows, int &ncols,
int &max_row_length);
double **ConvertStringMatrixToDoubleMatrix(char **str_matrix, int nrows,
int ncols);
int PrintMatrix(double **M, int nrows, int ncols);
int PrintMatrix(int **M, int nrows, int ncols);
int PrintVector(double *v, int ncols);
```
