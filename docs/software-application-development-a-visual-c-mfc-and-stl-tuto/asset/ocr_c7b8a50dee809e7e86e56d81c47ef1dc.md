```
//printf("\n Press return to continue ... \t\t\t time: %s\n",
    t_string);
printf("\n Press return to continue ... \n");
getchar();
}
// end for

// MEMORY DELETE
delete [] tour_vec;

return 0;
}
```

```
int FindCurrentTourPosition(int *tour_vec, int ncols)
{
    int i;

    //printf("\n FindCurrentTourPosition()\n");

    // Iterate through the vector to find the first negative,
    // non-node-filled, entry.
    for(i=0; i<ncols; i++)
    {
        if(tour_vec[i] < 0)
        {
            return i;
        }
    }

    // If no -ve value found then return the size of the array "ncols"
    return ncols;
}
```

```
int FindBranchNodes(int **A, int i, int ncols, int *branch_node_vec, int
    n_branch_nodes)
{
    int j;     // col index
    int cnt = 0;   // branch_node_vec[] offset index

    //printf("\n FindBranchNodes()\n");

    // Negate the branch_node_vec
    for(j=0; j<ncols; j++)
    {
        branch_node_vec[j] = -1;
    }

    // Iterate over the cols of A for the current row (i), recording
    // those with one's (1), indicating node connections.
    for(j=0; j<ncols; j++)
    {
        if(A[i][j] == 1)
        {
            branch_node_vec[cnt] = j;
            cnt++;
        }
    }

    n_branch_nodes = cnt;    // update the number of connecting/branch
    nodes
}
```