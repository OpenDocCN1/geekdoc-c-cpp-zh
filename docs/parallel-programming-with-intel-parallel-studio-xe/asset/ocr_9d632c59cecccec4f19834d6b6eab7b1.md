Notice that the outer loop from the original serial code no longer exists. Iteration through the `Test_data` file is controlled by incrementing variable `i` in the first stage of the pipeline.

You can pass tokens between the filters. In the example here, the value of the variable `i` is passed in and out of the different filters.

The `ntoken` parameter controls the level of parallelism. In Listing 7-17, all the filters are of type `filter::serial_in_order`, so the value of `ntoken` has no effect.

Listing 7-18 shows an alternate middle filter, which is of type `filter::parallel`. By doing this you will be changing the design so that the middle pipeline stage is using multiple consumer/producers, as shown in Figure 7-8. When this filter is used, multiple tokens can be processed by the filter. In this situation the parameter `ntoken` limits the number of tokens that can be in flight at any one time.

The `flow_control fc` object is used to control the pipeline and indicates to the scheduler when the pipeline should stop.

As in the OpenMP version, the `LineIn` and `LineOut` arrays are promoted to be two-dimensional arrays.

![](bbox=[0.09, 0.41, 0.13, 0.47])

# LISTING 7-17: A pipelined application using TBB

```
using namespace tbb;

int main()
{
    int i = 0;

    int ntokens = 24;
    FILE *pFile = fopen("..\\Test_Data", "r*");
    if (!pFile) { printf("Couldn't open Test.Data"); exit(999); }

    FILE *pOutputFile = fopen("TBB_Squared.Data", "w*");
    if (!pOutputFile) { printf("Couldn't open OpenMP_Squared.Data"); exit(999); }

    parallel_pipeline(
        ntokens,
        tbb::make_filter<void, int>(
            filter::serial_in_order, [&, &pFile](flow_control& fc) -> int {
                if (i < NUM_LINES)
                {
                    for (int j = 0; j < LINE_LENGTH; j++)
                        fscanf(pFile, "%d", &LineIn[i][j]);
                    return i++;
                }
                else
                {
                    fc.stop();
                }
                return -1;
            }) &
        tbb::make_filter<int, int>(
            filter::serial_in_order, [](int i) -> int {
                parallel_for (size_t(0), (size_t)LINE_LENGTH, [&](size_t j) {
```