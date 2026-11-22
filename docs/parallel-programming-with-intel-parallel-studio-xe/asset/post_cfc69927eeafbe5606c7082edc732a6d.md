
Listing 15-2 shows the Tracks class that is used to hold all the track information. At run time more than 20,000 track details are held in the instantiation of this class. Notice again, like the Stations class previously discussed, a number of pointers are used to hold dynamically allocated memory. When ArBB is added to the code, one of the first things to address is to replace the dynamically allocated structures with ArBB containers.

![](img/95510668a15e5b51abb9eb70491c7c24_457_0.png)

## LISTING 15-2: The Tracks class in the serial version of the code

```
// NOTE: See class.h for complete listing.
// The listing here is not intended to be compiled.

class Tracks
public:
    unsigned int nStations;
    unsigned int nTracks;

    ftype *MC_x, *MC_y, *MC_z, *MC_px, *MC_py, *MC_pz, *MC_q;
    int *nHits, *NDF;
    ftype **hitsX, **hitsY;
    ftype **hitsZ, **hitsY2;
    int **hitsIsta;

    void init( int ns, int nt )
    {
        nTracks = nt;

        MC_x = ( ftype* ) malloc( sizeof( ftype ) * nt );
        // repeat for : MC_y MC_z MC_px MC_py MC_pz MC_q NHits
        // NDF hitsX hitsY hitsIsta

        memXPool = ( ftype* ) malloc( sizeof( ftype ) * nt * nStations );
        // repeat for : memXPool memIstaPool hitsX hitsY2
    }

    ~Tracks() { }

    void setHits( int i, int *iSta, ftype *hx, ftype *hy )
    {
        // record hits
    }

private:
    ftype *memXPool, *memYPool;
    int *memIstaPool;
};
```

## INTERVIEW Q1: WHAT WAS THE HARDEST PART OF USING ARBB IN THE TRACK-FITTING CODE?

The original code was developed without “parallel programming” in mind, and it didn’t follow a particular programming model. We had various contributors along the road. When focusing on “minimal changes,” the programming model of choice is obviously to augment code with pragmas or directives, to aim for SIMD vectorization, and to harvest parallelism across cores using multithreading. Using ArBB caused us to think about parallel operators and “what to do” rather than “how to do it.” Instead of employing (nested) loops, we had to collect data in “dense containers” (arrays) and modify our data model. On the other hand, this helped us understand our own code better. To summarize, we had to think through the workload instead of applying hints to our existing code. We’re looking forward to a more math-style formulation in order to stick with an algorithmic description of our work, and to have more descriptive/expressive code in the future because of using Intel ArBB.

## Track Fitting

After determining the track by successive plane hits, track-fitting algorithms are then applied to smooth out any track irregularities due to inaccuracies along the paths. This forms the bulk of the work in this case study.

Successive station hits of a particular track may not follow a highly accurately determined track, due to noise and other inaccuracies. Track fitting is used to minimize how close the measured hits are to what they are assumed to be for a particular fit hypothesis. By using a particle’s location at one station, the environment between it and the next station, together with the physical properties of the particle, a prediction can be made as to where the particle will hit the following station. A weighted average is then taken between the recorded hit position and the predicted hit position to determine the actual particle position.

## Kalman Filter Overview

The Kalman filter is a mathematical method designed to filter out noise and other inaccuracies in measurements observed over time. It is used in almost all high-energy physics experiments to carry out track fitting. The Kalman filter calculates estimates of the true values of measurements recursively over time using incoming measurements and a mathematical process model.

Determining a track requires two things:

- A model that approximates the track’s trajectory
- An understanding of the physical properties of the detector

The Kalman filter is very good at this because it can determine the presumed path and take all the complications of an irregular topology (both of the physical detector and nonlinear magnetic field) in its stride.

Figure 15-5 shows a Kalman filter-based track fitting. As more track hits are corrected, the confidence about the track is increased and the predicted precision becomes higher. This is shown in the illustration by the decreasing thicknesses of the prediction arrows. Various filtering effects are applied to arrive at the final track’s trajectory positions.

![](img/95510668a15e5b51abb9eb70491c7c24_459_0.png)

FIGURE 15-5: Using a Kalman filter to obtain an accurate path

## Kalman Filter Steps

Figure 15-6 shows the steps of a Kalman filter. The symbol x is the state vector of the particle at each plane (position and velocity), and C is the covariance (confidence) matrix. The other symbols represent the magnetic field and various states of the system:

- The initial approximation step sets an approximate value of the vector x0 and the covariance matrix C0.
- The prediction step describes the deterministic changes of the vector over time to an adjacent station.
- The process noise step describes probabilistic deviations of the vector due to noise (qk), and so on.
- The final step filters the actual values Mk, Hk, and Vk, taking into account the previous three steps.

The CBM team at GSI has implemented a fast Kalman filter for use in the track-fitting stage of their high-energy particle analysis. For each track, two arrays are maintained — one for particle state (position, velocity, and momentum), and another for the covariance values used for determining trajectory confidence. The filter is applied to each track in turn at each station along its trajectory to smooth out inaccuracies and errors, and used to derive a corrected track position.

![](img/95510668a15e5b51abb9eb70491c7c24_460_0.png)

FIGURE 15-6: The Kalman filter operation

The filter has been implemented using single-precision floating-point calculations. (Traditional Kalman filters use double precision.) Additional research has been applied to ensure that working with single precision gives an accurate enough result. Using single precision over double reduces the space needed to store the data by half and results in faster calculations.

> **INTERVIEW Q2: WHAT WAS THE EASIEST PART OF USING ARBB?**
> 
> Once we had stepped back from our original data design and looked at the big picture, we found that the vector-processing style of the original code and the loop-oriented code was easily modified to use the map-operator and elemental functions of ArBB. It seemed a very natural fit.

## WHAT IS ARRAY BUILDING BLOCKS?

ArBB is C++ template library that provides a high-level data parallel programming solution intended to free developers from dependencies on low-level parallelism mechanisms and hardware architectures.

ArBB is designed to take advantage of multi-core processors, many-core processors, and GPUs. Under normal use, ArBB applications are automatically free of data races and deadlocks. Its main features are as follows:

- Has its own embedded language
- Uses dynamic compilation with just-in-time (JIT) compiler
- Provides implicit parallelism for computationally intensive maths
- Works across multiple cores and varying SIMD widths
- Provides structured data parallelism (patterns) with no data races
- Uses separate memory space with no pointers
- Does not require synchronization primitives

The essence of ArBB is collections (containers) and their associated operators. Collections are designed to work on arrays. The arrays can be any size and dimension, regularly or irregularly shaped. Containers either are bound to existing C/C++ data and take on the size and shape of the bound data, or they can be constructed independently without any binding. An ArBB range is used to transfer data from the ArBB code to the C/C++ code.

Once a set of containers is bound to existing data entities, you can work on them as though they were single variables. For example, if containers a, b, and c have been declared and bound to three separate C/C++ arrays (of any dimension), they may be processed as if normal single variables:

```
A = a + (B * C);
```

ArBB will produce executable code that fully utilizes any SIMD instructions and multiple cores available to carry out the operation. This is done without any further intervention by the programmer.

In general, when a container appears on both the left and right side of an expression, ArBB generates a result as if all the inputs were read before any outputs are written. In practice, you must put this expression within a function and invoke that function with a call operation.

ArBB is delivered as a library that provides data collections, operators for data processing, and an associated syntax.

As shown in Figure 15-7, the application code is written in C/C++ and looks like fairly standard nonthreaded code. You add ArBB code using a C++ API.

![](img/95510668a15e5b51abb9eb70491c7c24_461_0.png)

FIGURE 15-7: The ArBB platform
