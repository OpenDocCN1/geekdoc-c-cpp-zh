```
int main (int argc, char **argv)
{
    int numThr = atoi (argv[1]);

    #pragma omp parallel num_threads(numThr)
    cout << "Hello from thread " <<
    Omp_get_thread_num () << endl;

    return 0;
}
```

![](bbox=[0.5, 0.12, 0.78, 0.5])

FIGURE 8.1 UML sequence diagram of a possible execution of our “Hello World” program with four threads.

OpenMP will by default use as big a team of threads as the number of available cores in the system. The size of the team can be controlled:

+   • Universally, i.e., for all OpenMP programs, via the OMP_NUM_THREADS environment variable:

```
$ echo ${OMP_NUM_THREADS} # to query the value
$ export OMP_NUM_THREADS=4 # to set it in BASH
```

+   • At the program level: via the omp_set_num_threads function:

```
void omp_set_num_threads(int n); // size of the team of threads (<-
OMP)
```

The omp_get_num_threads call returns the active threads in a parallel region. If it is called in a sequential part it returns 1.

+   • At the pragma level: via the num_threads clause, as seen in Listing 8.1, line 12.

The lower an item is in the above list, i.e., the more specific it is, the higher precedence it has.