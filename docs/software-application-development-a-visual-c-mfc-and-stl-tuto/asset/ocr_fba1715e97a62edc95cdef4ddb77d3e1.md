```
{
    ResetTourVector(tour_vec, in_tour_vec, ncols);
}
// end while

// Get the time of the end of this loop
seconds = time(NULL); // get seconds elapsed since 1-1-1970
strftime(t_string, 20, "%H:%M:%S", localtime(&seconds)) ;
// get the local time as a string

// Print msg. end of current node/block
sMsgTemp.Format("\n BuildTour()\n");
sMsg += sMsgTemp;
sMsgTemp.Format("\n End of for node = %d\n time: %s\n", node,
t_string);
sMsg += sMsgTemp;
AfxMessageBox(sMsg, nType, nIDHelp);
}
// end for

// MEMORY DELETE
delete [] tour_vec;

return;
}
```

The workings of the BuildTour() function are somewhat difficult to understand since recursion is involved. Hence, the interested reader may like to experiment with the exploratory code provided in Appendix C, a Win32 Console Application titled NodeArcConnectivity that finds tours in a node-arc incidence matrix of 1s and 0s. The numerous output statements clarify the order of operations in the BuildTour() function and the manner in which it is recursively called.

At the start of the BuildTour() function mentioned earlier, the tour vector to be constructed is assigned the incoming tour, since the function is called recursively, and an incomplete tour needs to be initially copied before it can be worked upon further to be completed.

The main for loop iterates over the nodes/blocks in the node array/vector "node_vec" initially the "node_vec" contains all source nodes from which a tour may start, but during the tour building process, this "node_vec" contains the branch nodes, i.e., nodes that may be branched to, from a branch point. For the previous example, the initial node vector contains source block E4 followed by "-1" values for the remaining entries. However, three branches, and hence recursive calls, occur: (1) F5 branches to B1 and C2, (2) C2 branches to A0 and I8, and (3) D3 branches to G6 and J9. Hence, when iterating through the algorithm, these branch nodes will be used in the node vector.

At the start of the for loop, the current tour position, found using FindCurrentTourPosition(), is that of the first negative number in the incoming "tour_vec" initially the elements are initialized to be uniquely negative numbers, and node/blocks visited have uniquely nonnegative numbers. The node to be added to the tour is that in the "node_vec" for the current iteration. The CheckRepeatedEntries() function simply checks the tour for repeated numbers, signifying a feedback loop in the model: if there are repeated numbers, then a call is made to SaveTourVector() (discussed in the following).

The while loop iterates until a block-to-block tour is complete. Initially the current position in the evolving "tour_vec" at which a new entry should be placed is obtained (FindCurrentTourPosition()). Then three clauses of an if-else statement concerning the number of branch nodes, "n_branch_nodes", found by a call to NumberOfOnesOnMatrixRow() are tested: (1) if there are no branch nodes, then the tour ends at an Output block, and the tour may be saved using SaveTourVector(); (2) if there is just one branch node, then the tour progresses to that connected node; and (3) if there is more than one branch node, then the nodes are found using FindBranchNodes(), and the BuildTour() function is recursively called, passing in "branch_node_vec", to continue the search process.