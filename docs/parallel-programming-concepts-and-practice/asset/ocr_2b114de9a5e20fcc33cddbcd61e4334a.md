```
min(diag,
    min(abve, left));
}
}
// here we have to compute the index of the last row
const index_t last_row = num_features & 1;
const value_t result = penalty[last_row*lane+num_features];
delete [] penalty;
return result;
}
```

# Listing 7.21: Linear memory implementation of the DTW similarity measure.

At this point, we can call the host_dtw method in the main function. The corresponding code snippet is shown in Listing 7.22. First, we allocate host-sided memory for the storage of the time series data and the distance vector dist in Lines 20–23. Second, we generate m = 2^(10) database entries each of length n = 128 in Line 32 using the generate_cbf method defined in the header file cbf_generator.hpp. For the sake of simplicity, we have chosen Q = S^(0) in this example. Hence, we pass the data pointer as first argument which is reserved for the query and, as expected, again as second argument which corresponds to the database. The array label_t stores the class labels being either 0 (Cylinder), 1 (Bell), or 2 (Funnel). They were used later for a simple consistency check. Third, we compute all DTW distances using a call to host_dtw in Line 32. Finally, we print some distance scores and clean up the memory.

```
#include "./../include/cbf_generator.hpp" // generate_cbf
#include "./../include/hpc_helpers.hpp" // timers

// define the used data types
typedef uint64_t index_t;
typedef uint8_t label_t;
typedef float value_t;

int main () {
// the shape of the data matrix
constexpr index_t num_features = 128;
constexpr index_t num_entries = 1UL << 20;

// small letters for host arrays
value_t * data = nullptr, * dist = nullptr;
label_t * labels = nullptr; // C,B,F encoded as 0,1,2

// malloc memory
cudaMallocHost(&data, sizeof(value_t)*num_features); CUERR
cudaMallocHost(&dist, sizeof(value_t)*num_entries); CUERR
cudaMallocHost(&labels, sizeof(label_t)*num_entries); CUERR

// create CBF data set on host
TIMERSTART(generate.data)
```