Listing 15-2 shows the Tracks class that is used to hold all the track information. At run time more than 20,000 track details are held in the instantiation of this class. Notice again, like the Stations class previously discussed, a number of pointers are used to hold dynamically allocated memory. When ArbB is added to the code, one of the first things to address is to replace the dynamically allocated structures with ArbB containers.

![](bbox=[0.03, 0.22, 0.08, 0.28])

# LISTING 15-2: The Tracks class in the serial version of the code

```
// NOTE: See class.h for complete listing.
// The listing here is not intended to be compiled.

class Tracks
{
public:
    unsigned int nStations;
    unsigned int nTracks;

    ftype *MC_x, *MC_y, *MC_z, *MC_px, *MC_py, *MC_pz, *MC_q;
    int *nHits, *NDF;
    ftype **hitsX, **hitsY;
    ftype **hitsX2, **hitsY2;
    int **hitsIsta;

    void init( int ns, int nt )
    {
        nTracks = nt;

        MC_x = ( ftype* ) malloc( sizeof( ftype ) * nt );
        // repeat for : MC_y MC_z MC_px MC_py MC_pz MC_q NHits
        // NDF hitsX hitsY hitsIsta

        memXPool = ( ftype* ) malloc( sizeof( ftype ) * nt * nStations );
        // repeat for : memYPool memIstaPool hitsX2 hitsY2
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