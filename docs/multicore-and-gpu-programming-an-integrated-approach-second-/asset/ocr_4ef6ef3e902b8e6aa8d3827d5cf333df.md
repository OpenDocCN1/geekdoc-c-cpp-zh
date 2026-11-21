```
// initialization code for item
...
world.send(1, 0, item); // send to process 1, with tag 0
}
else
world.recv(0, 0, item); // receive from process 0
```

The separation of structure and content is suitable for data structures that keep a fixed memory layout (e.g., a fixed size array) throughout the program's execution. It is essentially the same restriction that permits the creation of MPI's derived datatypes. However, Boost.MPI greatly simplifies this approach, requiring just the use of two functions:

+   * mpi::skeleton(): for capturing and communicating the structure, memory layout, or skeleton of an object.
+   * mpi::get_content(): for communicating the actual data that populate the skeleton.

The user must still supply a serialize function along the lines described previously. Serializing an instance of a class allows Boost.MPI to extract all the necessary information about the location and size of its data members, which is mirroring the procedure followed for the definition of a derived datatype (see Section 5.15.1).

The example in Listing 5.34 serves as a guideline for the use of these two functions, and it is in no way complete or optimized. It shows the outline of a master-worker configuration, where the master distributes work items to the worker processes in a round-robin fashion. Section 5.25 offers a more complete coverage of this scenario.

# Listing 5.34: A Boost.MPI-based outline of a master-worker setup that uses skeleton communications to speed up data exchange.

```
// File : BoostSkeleton.cpp

struct WorkItem
{
public:
    int param1;
    double param2;
    string param3;

template < class Arch > void serialize (Arch & r, int version)
{
    r & param1;
    r & param2;
    r & param3;
}
};

//=======================================================================
int main (int argc, char **argv)
```