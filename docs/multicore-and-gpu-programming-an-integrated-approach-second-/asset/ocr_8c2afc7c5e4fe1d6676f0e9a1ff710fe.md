The busyNodes variable counts down the worker processes remaining with assigned work (line 394). Once this reaches 0, the master process terminates the program by saving the resulting image (line 413) and shutting down the MPI runtime.

```
if (rank == 0) // master code
{
    double upperCornerX, upperCornerY;
    double lowerCornerX, lowerCornerY;
    double partXSpan, partYSpan;
    int Xparts, Yparts;
    int imgX = 4096, imgY = 2160;

    upperCornerX = atof (argv[1]);
    upperCornerY = atof (argv[2]);
    lowerCornerX = atof (argv[3]);
    lowerCornerY = atof (argv[4]);

    // make sure that the image size is evenly divided in work <-
    items
    Xparts = (int) ceil (imgX * 1.0 / workItemsPixelsPerSide);
    Yparts = (int) ceil (imgY * 1.0 / workItemsPixelsPerSide);
    imgX = Xparts * workItemsPixelsPerSide;
    imgY = Yparts * workItemsPixelsPerSide;

    partXSpan = (lowerCornerX - upperCornerX) / Xparts;
    partYSpan = (upperCornerY - lowerCornerY) / Yparts;
    unique_ptr<MandelWorkItem> make_unique<MandelWorkItem> (imgX, imgY, <-
        Image::format_RGB8888);

// prepare the work items in individual structures
unique_ptr<MandelWorkItem[]> w = make_unique<MandelWorkItem[]>
    [](Xparts * Yparts);
for (int i = 0; i < Xparts; i++)
    for (int j = 0; j < Yparts; j++)
    {
        int idx = j * Xparts + i;

        w[idx].upperX = upperCornerX + i * partXSpan;
        w[idx].upperY = upperCornerY - j * partYSpan;
        w[idx].lowerX = upperCornerX + (i + 1) * partXSpan;
        w[idx].lowerY = upperCornerY - (j + 1) * partYSpan;

        w[idx].imageX = i * workItemsPixelsPerSide;
        w[idx].imageY = j * workItemsPixelsPerSide;
        w[idx].pixelsX = workItemsPixelsPerSide;
        w[idx].pixelsY = workItemsPixelsPerSide;
    }

// now distribute the work item to the worker nodes
unique_ptr<int[]> nodeCores = make_unique<int[]>(0);
unique_ptr<int[]> workItemsAssignedToNode = make_unique<int[]><-
    []>()();
```