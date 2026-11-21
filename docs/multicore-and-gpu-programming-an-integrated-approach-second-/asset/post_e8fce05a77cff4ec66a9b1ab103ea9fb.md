
However, unlike access to global memory, access to shared memory does not cause the execution of another ready warp, in order to hide the delay, which makes shared-memory bank collisions a problem.

Section 6.7.3 provides more information on the handling of banks and how a modification of our histogram example can eliminate bank conflicts.

## 6.6.3 Constant memory

Constant memory may sound like a variation of ROM, but in reality it is just a portion of the off-chip device memory that is dedicated for holding constant data. Current specifications restrict constant memory to 64 KiB. Constant memory offers two important characteristics: firstly it is cached and secondly it supports broadcasting a single value to all the threads of a warp. NVIDIA GPUs provide 8 KiB of cache memory per multiprocessor for the contents of the constant memory (compute capability 6.0 is an exception with just 4 KiB). These characteristics make constant memory a good candidate for placing frequently reused data that are not to be modified, saving in the process the precious little shared memory available.

Constant memory also serves for holding the function parameters that are passed to a kernel. These parameters cannot exceed a total maximum of 4 KiB.

A variable can be allocated in constant memory via the __constant__ specifier.14

```
__constant__ int ITERLIMIT = 1000;
```

Since the introduction of the Fermi architecture, all NVIDIA GPU offerings sport an L2 cache which handles all memory transactions and not just the ones involving constant memory. This makes the use of constant memory specifically a less attractive prospect on newer machines.

The only serious restriction involves the 64 KiB size limit. If the data to be processed exceed this limit, then one solution to making them available via the constant memory is to break them into “tiles” or blocks that satisfy the limit and process them one after the other. The host has the capability to change the contents of constant memory (after all it is only “viewed” as constant from the device), via the cudaMemcpyToSymbol template function:

```
template <class T > cudaError_t cudaMemcpyToSymbol (
    const T & symbol, // destination of copying operation
    const void *src, // Source address
    size_t count, // Number of bytes to copy
    size_t offset = 0, // Offset from start of symbol
    enum cudaMemcpyKind kind = cudaMemcpyHostToDevice);
```

14 Pitfall: Variables that are allocated in constant memory should not be passed by reference from the host as parameters to a kernel. The compiler will not complain but the kernel will fail when trying to access the variable.

![](img/3bb2d26f75394d1c5a3c31f11b290faf_448_0.png)

As an example for the use of constant memory, we will explore the implementation of the Hough transform. The Hough transform is an image feature extraction technique that allows the detection of straight lines in an image. More elaborate shapes, both ones with analytical and non-analytical representations, can also be detected with the use of the generalized Hough transform that has been proposed in 1981 by D.H. Ballard [9]. Our example focuses on the simple line-detecting version.

The linear Hough transform operates on black-and-white images that are typically the product of an edge detection filter that helps eliminate from further consideration pixels that are not part of a line. The Hough transform is essentially a pixel voting system, where each possible line in a discrete space is “voted for” by the pixels that can potentially belong to it. The lines that get the most votes are the ones that are detected. The theory behind it is explained below.

The $(x, y)$ Cartesian coordinates of a point belonging to a straight line are bound by the following equation:

$y = slope \cdot x + intercept$.

If $r$ is the distance of the line from the origin and $\theta$ is the angle formed as illustrated in Fig. 6.12, then $(x, y)$ are connected via:

$y = -\frac{cos(\theta)}{sin(\theta)}x + \frac{r}{sin(\theta)}$,

which can in turn be written as follows:

$r = x \cdot cos(\theta) + y \cdot sin(\theta)$.

(6.2)

During the application of the Hough transform, each lit pixel $(x, y)$ of the image examined could be a part of a whole family of lines as shown in Fig. 6.13. By iterating

![](img/3bb2d26f75394d1c5a3c31f11b290faf_449_0.png)

**FIGURE 6.13** An example of six \((\theta, r_i)\) pairs of line parameters that would be associated with the pixel shown. The maximum possible line distance \(rMax\) for a \(w \times h\) image is also shown, assuming the axes' origin is at the image center.

over the possible angles \(\theta\), we can calculate the corresponding \(r(\theta)\) via Eq. (6.2). To make the calculation tractable, the possible angles are taken from a limited set (e.g., from 0 to 180 degrees in 1-degree increments). The final piece of the puzzle is the “accumulator”, a matrix of counters indexed by \(\theta\) and \(r(\theta)\), which are incremented when a pixel that “fits” the corresponding line is examined.

Obviously, a similar “quantization” process is applied for the calculated distances \(r(\theta)\), so that the accumulator matrix can be accessed. The number of bins to be used for \(r\) is dictated by the desired accuracy, but in our case it is actually restricted by the size of available shared memory, since maintaining a local accumulator per thread block would benefit the speed of the calculation.

A simple CPU implementation of the linear Hough transform is shown in Listing 6.11. A key observation to understanding the implementation(s) discussed in this section is that the axes’ origin is assumed to be on the image center, making the distance of the lines examined ranging between \([-rmax, rmax]\) (see Fig. 6.13).

Listing 6.11: A simple CPU implementation of the linear Hough transform.

```
// File : hough/hough.cu

const int degreeInc = 2;
const int degreeBins = 90;
const int rBins = 100;
const float radInc = degreeInc * M_PI / 180;
//********************************************************
void GPU_HoughTran (unsigned char *pic, int w, int h, int **acc)
{
    float rmax = sqrt (1.0 * w * w + 1.0 * h * h) / 2;
    //acc = new int[rBins * 180 / degreeInc];
    memset (acc, 0, sizeof (int) * rBins * 180 / degreeInc);
    int xcent = w / 2;
    int ycent = h / 2;
    float rScale = 2 * rmax / rBins;
    for (int i = 0; i < w; i++)
    for (int j = 0; j < h; j++)
    {
        int idx = j * w + i;
        if (pic[idx] > 0)
        {
            int xCoord = i - xcent;
            int yCoord = ycent - j; // y-coord has to be reversed
            float theta = 0;
            for (int tIdx = 0; tIdx < degreeBins; tIdx++)
            {
                float r = xCoord * cos (theta) + yCoord * sin (theta);
                int rIdx = (r + rmax) / rScale;
                (**acc)[rIdx * degreeBins + tIdx]++;
                theta += radInc;
            }
        }
    }
}
```

As discussed previously, the two nested loops of lines 17 and 18 iterate over all the pixels of the examined image and update the accumulator matrix for any pixel found to be lit (condition of line 21). The (i, j) indices used to access a pixel's state are converted to appropriate (xCoord, yCoord) coordinates by lines 23 and 24, before the loop of lines 26–33 calculates and “quantizes” the (θ, r) values of the possible lines to produce the (tIdx, rIdx) indices for updating the accumulator matrix (line 30). Line 29 quantizes r, while θ escapes the need for conversion by maintaining a separate variable for tIdx.

The expression for converting r(θ) into rIdx (line 29) incorporates an offset (+ rmax as r could be negative and rIdx has to start from zero), and a scaling operation (divided by the full extent of the range 2 * rmax and multiplied by rBins) so that the [−rmax, rmax] range is mapped to [0, rBins)

The GPU implementation shown in Listing 6.12 uses two arrays (d_Cos and d_Sin) allocated in constant memory for holding the precomputed values of the sine and cosine functions. As only a small subset of angles are tested (a number of degreeBins that cover the range θ ∈ [0, 180°) in increments of degreeInc), there is no need to calculate the cosine and sine terms of line 28 multiple times. The host cal-
