![](bbox=[0.335, 0.115, 0.735, 0.35])

FIGURE 9.6 Speedup achieved by the multi-threaded image matching program of Listing 9.14 for the mutual information computation. Displayed data points were averaged over 100 runs. Overall execution and compute-only speedup are shown.

Listing 9.15: An example of how a non-static method can be used with the QtConcurrent namespace functions. Only the differences to Listing 9.14 are shown.

```
// File : image_matching/main_wrapper.cpp

class Image
{
...
public:
void calcProb();
...
};

/*********************************************************************
struct Wrapper
{
void operator()(Image *x)
{
x->calcProb();
}
};

/*********************************************************************
int main (int argc, char *argv[])
{
...
// pixel value probabilities calculation
target.calcProb ();

Wrapper w;
```