
The MandelResult class is responsible for representing the partial results that are generated from the worker threads. Similarly to the MandelWorkItem class, a static init method is provided for registering an MPI-derived datatype (lines 138–153) and for declaring the size in pixels of the subpicture each work item will generate (data member numitems).

A slight complication exists with the fact that MPI will not traverse pointers in communicating a data structure, i.e., it performs what is known as a shallow copy. In order to be able to communicate back to the master process the pixel values (stored in a dynamically created array) of a subpicture and the coordinates where it belongs, the following approach is used:

- The imgPtr array, which is used for holding the pixel values, is extended upon allocation by 2 elements (lines 126 and 133). The extra space is used to hold the imageX and imageY subpicture coordinates (lines 127–128 and 133–135). The init method of lines 131–136, which is separate from the constructor, allows the initialization of an object past its construction (e.g., after an array of MandelResult objects is created).

- The derived datatype is basically a 1D array of integers, which is defined by the static initType method (lines 138–153). Method initType is called once by all nodes during setup (line 315).

Given this design, the use of the derived datatype is superfluous: it is just an array. The idea is this code could be used as the foundation for another master–worker application, where a different type of result would need to be communicated. Along these lines, the MandelResult class is also equipped with a getResultSize method which currently returns one by default. This could be used in a future extension of the code, if variable-size work items were to be used, resulting in variable-size result sets.

The alternative to the above would be to use MPI_Pack/MPI_Unpack with all the additional overhead that is entailed.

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
};

120 };
121 MPI_Datatype MandelResult::type;
122 int MandelResult::numitems;
123 //
124 MandelResult::MandelResult(int ix, int iy)
125 {
126 imgPtr = make_unique<int[]>(numitems+2); // +2 to hold imageX <-
127 and imageY
128 imgPtr[numitems] = ix;
129 imgPtr[numitems+1] = iy;
130 }
131 //
132 void MandelResult::init(int ix, int iy)
133 {
134 imgPtr = make_unique<int[]>(numitems+2); // +2 to hold imageX <-
135 and imageY
136 imgPtr[numitems] = ix;
137 imgPtr[numitems+1] = iy;
138 }
139 //
140 void MandelResult::initType(int s)
141 {
142 numitems = s;
143 int blklen;
144 MPI_Aint disp;
145 MPI_Datatype types;
146 blklen = numitems + 2;
147 types = MPI_INT;
148 disp = 0;
149 MPI_Type_create_struct (1, &blklen, &disp, &types, &type);
150 MPI_Type_commit (&type);
151 }
```

The MandelCompute class is fairly unchanged from the version used in Listing 5.38. The main difference is that it is now operating on a MandelWorkItem object and a MandelResult object, which are supplied before the computation takes place.

```
//********************************************************************
// Class for computing a fractal set part
class MandelCompute
{
private:
    double upperX, upperY, lowerX, lowerY;
    int pixelsX, pixelsY, imageX, imageY;
    MandelResult *res;

    static int MAXITER;
    int diverge (double cx, double cy);

public:
    void compute ();
    void init ( MandelWorkItem * , MandelResult * ) ;
    MandelResult * getResult ( ) ;
} ;
int MandelCompute :: MAXITER = 255 ;

// ---------------------------------------------
int MandelCompute :: diverge ( double cx , double cy )
{
    int iter = 0 ;
    double vx = 0 , vy = cy , tx , ty ;
    while ( iter < MAXITER && ( vx * vx + vy * vy ) < 4 )
    {
        tx = vx * vx - vy * vy + cx ;
        ty = 2 * vx * vy + cy ;
        vx = tx ;
        vy = ty ;
        iter ++ ;
    }
    return iter ;
}

// ---------------------------------------------
void MandelCompute :: init ( MandelWorkItem *wi , MandelResult * r )
{
    upperX = wi -> upperX ; // local copies are used to speed up
    computation
    upperY = wi -> upperY ;
    lowerX = wi -> lowerX ;
    lowerY = wi -> lowerY ;
    imageX = wi -> imageX ;
    imageY = wi -> imageY ;

    res = r ;

    pixelsX = wi -> pixelsX ;
    pixelsY = wi -> pixelsY ;
}

// ---------------------------------------------
void MandelCompute :: compute ( )
{
    double stepx = ( lowerX - upperX ) / pixelsX ;
    double stepy = ( upperY - lowerY ) / pixelsY ;

    int * img = res -> imgPtr . get ( ) ; // shortcut
    for ( int i = 0 ; i < pixelsX ; ++ i )
    for ( int j = 0 ; j < pixelsY ; j ++ )
    {
        double tempX , tempY ;
        tempX = upperX + i * stepx ;
        tempY = upperY - j * stepy;
        img[j * pixelsX + i] = diverge (tempX, tempY);
    }
    img[pixelsX * pixelsY] = imageX;
    img[pixelsX * pixelsY + 1] = imageY;
}
//----------------------------------------------
MandelResult * MandelCompute::getResult()
{
    return this->res;
}
```

Following the best practices for thread setup, established in Section 3.3, the threads running on the worker nodes use a WorkerThread function object. Each WorkerThread instance is supplied references to the `inque` and `outque` objects (declared on lines 428 and 429, respectively), which are used in the worker process to traffic messages to and from the master process.

A thread runs for as long as a non-null MandelWorkItem reference is withdrawn from the inque (check at line 261). Upon termination, a thread deposits a NULL reference in the outque to signal the end of its stream of results.

```
//************************************************************
// Function object for use by the threads
class WorkerThread
{
private:
    int ID;
    int runs;
    shared_ptr<QueueMonitor<MandelWorkItem> > in;
    shared_ptr<QueueMonitor<MandelResult> > out;
public:
    WorkerThread(int i, shared_ptr<QueueMonitor<MandelWorkItem> > &, shared_ptr<QueueMonitor<MandelResult> > &);
    void operator() ();
};
//----------------------------------------------
WorkerThread::WorkerThread(int id, shared_ptr<QueueMonitor<MandelWorkItem> > &i, shared_ptr<QueueMonitor<MandelResult> > &o)
{
    ID = id;
    in = i;
    out = o;
    runs=0;
}
//----------------------------------------------
void WorkerThread::operator() ()
{
    unique_ptr<MandelCompute> c = make_unique<MandelCompute>();

    while(1)
    {
        MandelWorkItem * work = in->deque();

        if(work==NULL) break;

        MandelResult *res = out->reserve();
        c->init(work, res);
        in->release(work);

        c->compute();

        out->enque(res);
    }
    out->enque(NULL);
}
```

```
// ********************************
// Uses the divergence iterations to pseudocolor the fractal set
void savePixels( Uint32 * img, int *imgPart, int imageX, int imageY,
                 int pixel, int width)
{
    for (int i = 0; i < width; i++)
        for (int j = 0; j < height; j++)
        {
            int color = imgPart[j * width + i];
            img->setPixel( imageX + i, imageY + j, qRgb ( 256 - color, 256 - color, 256 - color));
        }
}
```

The most notable differences of the initial statements in the main function are that MPI_Init_thread is used to initialize the MPI runtime and that thread support is checked (rather forcibly) by an assertion on lines 297 and 298, respectively. In this version of the code, we use a single thread per process to conduct communications, thus requiring the MPI_THREAD_FUNNELED support. Using multiple threads for communication is left as an exercise.

The number of available cores is discovered via the call of line 293, and this is subsequently used to generate as many worker threads and to size the FIFO structures *inque and *outque accordingly.

The class method calls of lines 314-315 ensure that derived datatypes are available for MPI communications.

```
// ********************************
// main (int argc, char *arg[])
{
    int N, rank, numCores;
    double start_time, end_time;
    MPI_Status status;
    MPI_Request request;
```
