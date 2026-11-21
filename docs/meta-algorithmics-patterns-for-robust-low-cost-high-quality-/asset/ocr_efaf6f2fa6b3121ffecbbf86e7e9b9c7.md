![](bbox=[0.12, 0.1, 0.86, 0.52])

Figure 4.1 Original image with the filter “Lowpass Filter” selected. The image as shown has not been filtered yet. The lowpass filter is described in the text. Reproduced by permission of Cheyenne Mountain Zoo

The value $(S + 2B)^2/S^2$ in Table 4.1 represents the overhead of preparing the convolution operation for parallelism. For imaging applications, since the convolution operation is generally a function of real resolution, $B$ tends to be small when resolution is low, and large when resolution is high. Thus, larger images, which would tend to have large values of $S$, are also the ones with large values of $B$—as a result the *subimage convolution overhead ratio* is typical less than 1.1.

A second type of overhead is associated with the recursively scalable approach to image filtering—the overhead required to tessellate the original image and then restitch it after performing the parallel operations. This overhead grows as the number of subimages created increases; that is, as the number of subimages grows. Table 4.2 provides the relative overhead due to subimage formation and reversal. As is true for all timings reported in this book, processing times were obtained using built-in timing capabilities (e.g., using the QueryPerformanceCounter() Win32 API function).

These two types of overhead penalize the creation of subimages. However, they can be offset by the increased throughput provided by performing filtering on the smaller images.