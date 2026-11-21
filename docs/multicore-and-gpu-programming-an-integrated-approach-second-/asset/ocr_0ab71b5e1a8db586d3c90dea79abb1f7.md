The MandelResult class is responsible for representing the partial results that are generated from the worker threads. Similarly to the MandelWorkItem class, a static init method is provided for registering an MPI-derived datatype (lines 138–153) and for declaring the size in pixels of the subpicture each work item will generate (data member numitems).

A slight complication exists with the fact that MPI will not traverse pointers in communicating a data structure, i.e., it performs what is known as a shallow copy. In order to be able to communicate back to the master process the pixel values (stored in a dynamically created array) of a subpicture and the coordinates where it belongs, the following approach is used:

+   - The *imgPtr array, which is used for holding the pixel values, is extended upon allocation by 2 elements (lines 126 and 133). The extra space is used to hold the imageX and imageY subpicture coordinates (lines 127–128 and 133–135). The init method of lines 131–136, which is separate from the constructor, allows the initialization of an object past its construction (e.g., after an array of MandelResult objects is created).

+   - The derived datatype is basically a 1D array of integers, which is defined by the static initType method (lines 138–153). Method initType is called once by all nodes during setup (line 315).

Given this design, the use of the derived datatype is superfluous: it is just an array. The idea is this code could be used as the foundation for another master–worker application, where a different type of result would need to be communicated. Along these lines, the MandelResult class is also equipped with a getResultSize method which currently returns one by default. This could be used in a future extension of the code, if variable-size work items were to be used, resulting in variable-size result sets.

The alternative to the above would be to use MPI_Pack/MPI_Unpack with all the additional overhead that is entailed.

```
```
//********************************************************
class MandelResult
{
public: // public access is not recommended but it is used here to
        shorten the code
    unique_ptr<int[]> imgPtr=nullptr;
    // the needed imageX and imageY parameters, i.e., the location
    // where the subimage in bigger picture, are placed at the end
    // of the pixel buffer
    static int numitems; // not part of the communicated data
    static MPI_Datatype type;
    MandelResult() {};
    MandelResult(int x, int y);
    void init(int x, int y);
    int getResultSize() {return 1;}
    static void initType(int blkSize);
```
```