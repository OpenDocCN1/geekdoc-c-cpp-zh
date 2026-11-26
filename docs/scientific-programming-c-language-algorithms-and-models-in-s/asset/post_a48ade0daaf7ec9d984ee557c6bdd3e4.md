
## Hands on 12.5 - The diffusion coefficient

![](img/570d1241c963f2cc16893c13be889b10_382_0.png)

Compute the diffusion coefficient D(ρ) for ρ = 0.2, 0.4, 0.6 and 0.8. Repeat the same computation for lattices of different sizes (for example with L = 10, 20, 40 and 80) and verify that for larger lattice volumes the results are independent from the volume. The computation has to be performed in the region where (ΔR₀²(t))³ ≲ t, as finite size effects may occur in the region where the square root of the mean square displacement becomes of the order of the size of the lattice. However, the finite size effects on this lattice are rather limited: try to quantify them. How does D(ρ) depend on ρ?

Study a two-dimensional triangular lattice, with connectivity six (each site has six nearest neighbors). How does this case differ from the previous one?

The code simulating a lattice gas is probably a bit more complicated with respect to the ones we have dealt with so far. This is a good reason to subdivide it into several functions. The prototypes of the functions we use are:

```
double myInit(void);
long int initLattice(double rho);
void updateLattice(long int thisNumberOfParticles);
double measure(long int thisNumberOfParticles);
void myEnd(double averageKho);
```

The function myInit is called one time when the execution starts. It carries out the necessary initialization procedures. For example, it opens the output files, which are controlled by some global variables. Further on, we discuss how to identify the nearest neighboring sites in an efficient way, and how to efficiently initialize an array. The function initLattice is called each time the lattice is initialized to extract a new initial configuration, simulate its dynamics and extract the corresponding sample properties which allows us to evaluate the corresponding averages and their statistical errors. The function updateLattice is the motor of the program. It lets the time increase by one unit, during which we try to move a particle. The total number of times we try to do this is equal to the number of particles in the lattice. The function measure computes the relevant quantities (in our case this is the mean square distance) for which we then compute the averages. The function myEnd performs operations which need to be executed only once at the end of the code (for example, normalize average values, calculate their errors and close open files). The more important arrays we choose to use are

```
long int particleOfSite[L][L];
long int positionOfParticle[VOLUME][DIM];
long int truePositionOfParticle[VOLUME][DIM];
long int zeroPositionOfParticle[VOLUME][DIM];
```

where DIM is the spatial dimension of the system, which in our case is 2. We are defining a double link between particles and sites: each particle is linked to a site and each site is linked to a particle. When a particle moves from one site to another, we need to adjust the vector containing the particle coordinates, and the two arrays indicating which particle was at the old site and which one is at the new site. The array particleOfSite[x][y] keeps track of the label of the particle that occupies the site with coordinates x and y at a given time. If the corresponding site is empty, it is given the value MY_EMPTY. We use three vectors for the particles positions: zeroPositionOfParticle[VOLUME][DIM] contains the position at time zero, positionOfParticle[VOLUME][DIM] keeps track of the position at the current time (taking the periodic boundary conditions into account, i.e., these coordinates have values from 0 up to L - 1, and a particle leaving the lattice, reappears at the opposite side of the lattice), and truePositionOfParticle[VOLUME][DIM] which keeps track of the ‘absolute’ position obtained by neglecting the periodic boundary condition and used to compute the mean square displacement. The average values at various time instances calculated together with their respective statistical errors are kept in two arrays. We do not calculate the expected values at all times, but only at some selected time instances. To this end, we define the following two arrays

```
double averageDelta2[NUM_MEASUREMENTS];
double errorDelta2[NUM_MEASUREMENTS];
```

The constant NUM_MEASUREMENTS is defined as following

```
#define NUM_SWEEPS 1000
#define NUM_MEASUREMENTS 100
#define MEASUREMENT_PERIOD (NUM_SWEEPS / NUM_MEASUREMENTS)
```

In this way the total number of steps is guaranteed to be a multiple of the number of measurements. In the function init we include

```
if ((NUM_MEASUREMENTS * MEASUREMENT_PERIOD) != NUM_SWEEPS) {
    printf("Error: number of steps is not a multiple\n");
    printf("of number of measurements\n");
    exit(MY_EXIT_FAILURE);
}
```

The measurements therefore only takes place after every MEASUREMENT_PERIOD time steps. After calling the function updateLattice in the main function, we write

```
if ((sweep % MEASUREMENT_PERIOD) == 0) {
    double deltaR2 = measure(trueN);
}
```

where trueN contains the exact number of particles composing the considered sample. The function measure computes and returns the mean square displacement at the considered time. The omitted code includes the update of the averages and the errors.

In a code which is slightly more complex than the ones considered so far, it is useful to include and maintain some lines of code which verify its internal coherency. These are pieces of code which do not need to be executed in case we are sure everything works fine, but which help to identify incoherencies or signs of programming errors. They prove to be very useful when changing the code in order to generalize it or to include other functions. However, the coherence checks slow down the execution of the code. A good possible solution to this dilemma is based on using the preprocessor of the C language, discussed in Section 3.5. In this way certain lines of code are only conditionally included depending on whether a certain constant has been defined or not. By including at the beginning of our C code,

```
#define MY_DEBUG
```

we define a constant MY_DEBUG to which we do not attribute a specific value. The important thing is to define and include it in our program dictionary. For example, in the function main, we write

```
#ifdef MY_DEBUG
if (numMeasure > NUM_MEASUREMENTS) {
    printf("Error: numMeasure too large\n");
    exit(MY_EXIT_FAILURE);
}
#endif
```

```
averageDeltaR2[numMeasure] += deltaR2;
```

This stops the execution of the program with a message and an error code if numMeasure (a counter of the actually performed number of measurements) is too large. We know that if the program is correct this error should not occur as numMeasure cannot get to NUM_MEASUREMENTS. When writing or improving the program, we want to verify this condition to check whether we did not introduce any errors (e.g., logic or typographical) in the program. Program debugging, i.e., locating these errors, is a crucial aspect of programming. At the end of the debugging, we can simply remove the line which defines the variable MY_DEBUG, or add a line which cancels out its definition

```
#define MY_DEBUG
#undef MY_DEBUG
```

The myInit manages (one single time, at the beginning) the periodic boundary conditions. Usually the nearest neighbor in the +x-direction of the site with coordinates (x, y) has coordinates (x + 1, y). However, for the site with coordinates (L - 1, y) this becomes the site with coordinates (0, y). Managing this problem with if statements is extremely inefficient as it requires many operations for each site. A good solution consists in defining two vectors plusNeighbor[L] and minusNeighbor[L], of type long int, which are initialized by the following statements

```
for (i = 0; i < L; i++) {
    plusNeighbor[i] = i + 1 ;
    minusNeighbor[i] = i - 1 ;
}
plusNeighbor[L - 1] = 0 ;
minusNeighbor[0] = L - 1 ;
```

Now, the neighbor of (x, y) in the +x-direction has coordinates (plusNeighbor[x], y).

The code defining the particles initial configuration is executed in initLattice, each time a new sample is started. After the vectors have been initialized to MY_EMPTY, the following lines of code are executed:

```
trueN = 0;
for (x = 0; x < L; x++) {
    for (y = 0; y < L; y++) {
        randomNumber = a * randomNumber;
        r = (double)randomNumber * 1DoubleM;
        if (r < rho) {
            particleOfSite[x][y] = true;
            positionOfParticle[trueN][0] = x;
            positionOfParticle[trueN][1] = y;
            zeroPositionOfParticle[trueN][0] = x;
            zeroPositionOfParticle[trueN][1] = y;
            truePositionOfParticle[trueN][0] = x;
            truePositionOfParticle[trueN][1] = y;
            trueN++;
        }
    }
}
```

The function creates samples of variable density which on average is equal to rho. trueN is the actual number of particles of the sample under consid-
