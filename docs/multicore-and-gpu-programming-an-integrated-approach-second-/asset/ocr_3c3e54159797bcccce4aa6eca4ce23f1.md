```
{
    unique_ptr<MandelCompute> c = make_unique<MandelCompute>());

    while(1)
    {
        MandelWorkItem * work = in->deque();

        if(work==NULL) break;

        MandelResult res = out->reserve();
        c->compute( work, res);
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
            img->setPixel( imageX + i, imageY + j, qRgb ( 256 - color->
                256 - color. 256 - color));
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