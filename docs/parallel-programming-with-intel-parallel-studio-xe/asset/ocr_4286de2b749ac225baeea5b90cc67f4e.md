gets allocated dynamic memory within the `init` method, which is called by the `Stations` constructor.

Notice, too, that when `malloc` is used in the `init()` function, it creates enough space for all the stations. This is true for all 15 pointers that you can see.

![](bbox=[0.09, 0.215, 0.56, 0.415])

# FIGURE 15-2: Typical hits at stations along trajectory

# LISTING 15-1: The Stations class in the serial version of the code

```
// NOTE: See class.h for complete listing.
// The listing here is not intended to be compiled.

class Stations{
    public:
    int nStations;

    ftype *z, *thick, *zhit, *RL, *RadThick,*logRadThick,*Sigma,*Sigma2,*Sy;
    ftype (**mapX), (**mapY), (**mapZ); // polinom coeff.

    void initMap( int i, ftype *x, ftype *y, ftype *z )(// init code )
    Stations( int ns ) { init( ns );}
    void init( int ns )
    {
    // allocate memory all 7 stations are together
    nStations = ns;
    z = (ftype*)malloc(ns*sizeof(ftype));
    // ... repeat for thick zhit RL RadThick logRadThick Sigma
    // Sigma2 Sy mapX mapY mapZ mapXPool mapYPool mapZPool
    }

    ~Stations() { // free dynamically allocated memory }

    private:
    // pointers to private pool
    ftype *mapXPool, *mapYPool, *mapZPool;
    };
```