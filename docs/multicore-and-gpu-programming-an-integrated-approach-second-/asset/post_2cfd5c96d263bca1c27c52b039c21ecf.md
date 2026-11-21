
The required changes to the class template are minimal, as seen below.

### Listing 8.26: Essential modifications to Listing 8.25, so that there is an upper limit on the generated tasks during a tree traversal.

```
// File: k-ary2.cpp
// template < typename T > class KTree
{
    private:
    int k=0; // for k-ary tree
    int maxDepth;
    ...
};

//
template < typename T > void KTree < T >::addEdge ( int a, int b)
{
    nodes[a].children.push_back (b);
    nodes[b].parent = a;
    if(k < nodes[a].children.size()) k = nodes[a].children.size(); // <-
    get the tree degree when building it
}

//
template < typename T > void KTree < T >::preOrder ()
{
    int P = omp_get_num_procs();
    maxDepth = log( (2*P +1) * ( k -1) +1)/log( k ) -1;
#pragma omp parallel
{
#pragma omp single
#pragma omp taskgroup
preorder_aux (0, 0);
}
}

template < typename T > void KTree < T >::preOrder_aux ( int n, int depth)
{
    cout << nodes[n].data << endl;
    #pragma omp taskloop grainsize(1) if(depth <= maxDepth)
    for (int i = 0; i < nodes[n].children.size(); i++)
    preorder_aux (nodes[n].children[i], depth+1);
}
```

The major changes boil down to line 143, which is used to get the degree of the tree during the construction phase, lines 149–150, which compute the depth threshold of Eq. (8.7), and line 164, which incorporates an if clause in the taskloop directive. The same technique could be used for the filtering operation.

## 8.6 Synchronization constructs

Shared-memory, parallel program correctness hinges on the ability to perform changes to shared data items in a coordinated fashion. OpenMP provides a number of synchronization directives that serve two purposes: mutual exclusion and event synchronization.

Many of the directives presented in this section have been used and explained previously. This section serves to consolidate and complete the relevant discussion in one place.

The mutual exclusion directives ensure that certain blocks of code will be executed as critical sections. This category of directives includes:

- critical: Allows only one thread at a time, to enter the structured block that follows. The syntax involves an optional identifier:

```
#pragma omp critical [ ( identifier ) ]
    // structured block
}
```

The identifier allows the establishment of named critical sections. The identifier serves to group critical sections together: using the same identifier in different critical directives means that there can be only one thread at any time, executing any of the corresponding blocks. All critical directives without an identifier are assumed to have the same name. We can think of grouped critical constructs as using the same mutex. Obviously, explicitly naming the critical constructs can provide better performance, as it allows threads executing disjoint critical sections to do so concurrently.

- atomic: This is a lightweight version of the critical construct that uses platform-specific atomic machine instructions (like the Intel x86 CMPXCHG Compare and Exchange) to accelerate the execution of single-statement critical sections. Given that the statement should correlate closely with an atomic CPU instruction, the operations that can be “decorated” by an atomic directive are very limited.13 These operations are:

```
+++;
--;
x++;
++x;
x binop= expr;
x = x binop expr;
x = expr binop x;
```

where x has to be a variable of scalar type, binop can be one of
+, *, -, /, &, ^, |, << , or >>
and expr is a scalar expression.

Caution should be taken in the calculation of the expr above. In the following example:

```
#pragma omp atomic
    x += y++;
```

while the update to the x variable is atomic, the update to the y variable is not, and thus it could be the possible cause of a race condition. In that case a critical directive should be used instead.

- master: Forces only the master thread in a parallel region to execute a block of code. The master directive has no associated clauses and no implied barrier on entry to or exit from the corresponding block. This means that when a thread other than the master reaches this construct, it just skips over it.

The master directive can be reserved for I/O operations, like, e.g., updating the program status on the console, as the example shown below:

```
int examined = 0;
int prevReported = 0;
#pragma omp for shared( examined, prevReported )
for ( int i = 0 ; i < N ; i++ )
{
    // some processing
    // update the counter
#pragma omp atomic
    examined++;
// use the master to output an update every 1000 newly finished iterations
#pragma omp master
{
    int temp = examined;
    if ( temp - prevReported >= 1000 )
    {
        prevReported = temp;
        printf( "Examined %2.1f%%\n", temp * 1.0 / N );
    }
}
}
```

- single: Forces the execution of a block by one thread only. It is similar to the master directive, but for the implicit barrier at the end of the single block, which means that the two constructs are not interchangeable in general. The barrier can be eliminated by adding the nowait clause to the single directive.

We have seen multiple examples of the single directive in the previous sections, so we are repeating our discussion here for completeness. The single directive is typically paired with a `parallel` construct to limit the execution of certain parts of the code to one thread only. Notably, this problem does not exist with the `sections` or `task` constructs, as each thread is assigned specific work in these cases. In the following example, the processing of some arbitrary data can start only after they are read from a file. The `single` directive assigns this task to one of the team threads:

### Listing 8.27: An example of using the `single` directive to perform I/O prior to the processing of some data.

```
double data[ N ];
#pragma omp parallel shared( data, N )
{
#pragma omp single
{
    // read data from a file
}

#pragma omp for
for(int i = 0; i < N; ++i)
{
    // process the data
}
}
```

Could we possibly do the same with a `master` directive? The answer is given below, in the discussion of the `barrier` directive.

The second category of synchronization directives deals with events, including coordination, data consistency, and operation ordering:

- barrier: Explicit barrier directive that ensures threads begin/continue work after some point in time where certain conditions are met. All threads in a team must reach the barrier directive before execution can continue beyond that point. The barrier directive has no associated block. It is just placed inside an OpenMP work-sharing construct. The code in Listing 8.27 could be modified to use the `master` directive if an explicit barrier forced all threads to wait until the data have been read:

```
double data[ N ];
#pragma omp parallel shared( data, N )
{
#pragma omp master
{
    // read data from a file
}

#pragma omp barrier
}

#pragma omp for
for(int i = 0; i < N; i++)
{
  // process the data
}
}
```

- taskwait: This is the barrier equivalent for tasks generated from a particular parent task. While the barrier directive applies to a team of threads, the taskwait directive applies to a group of tasks.

Listing 8.28 shows how we can utilize taskwait for the postorder traversal of a binary tree. In a postorder traversal, a node is processed only after all its children have been processed.

### Listing 8.28: A postorder traversal of a binary tree.

```
// File : tree_postOrder.cpp

// template structure for a tree node
template < class T > struct Node
{
  T info;
  Node *left, *right;

  Node ( int i, Node < T > *l, Node < T > *r) :
    info ( i ), left ( l ), right ( r ) { }
};

// function stub for processing a node's data
template < class T > void process ( T item)
{
#pragma omp critical
  cout << "Processing " << item << " by thread " <<
    omp_get_thread_num () << endl;
}

//
template < class T > void postOrder (Node < T > *n)
{
  if ( n == NULL)
    return;

#pragma omp task
  postOrder (n->left);
#pragma omp task
  postOrder (n->right);
#pragma omp taskwait
  process (n->info);
}
