variants are not available and/or thread safety is required, although this could come at a significant performance penalty.

For example, Listing 8.41 using the non-reentrant strtok17 parsing function achieves thread safety by blocking access to strtok while it is being used, effectively making the program sequential.

Listing 8.41: A multi-threaded program that uses tasks to parse two strings concurrently. A lock makes sure that only one of the two threads gets to use the strtok function each time.

```
```cpp
// File : thrsafe_strtok.cpp
// ...
omp_lock_t l;
//
void threadSafeParse (char *s, const char *delim)
{
  omp_set_lock (&l); // acquire the lock
  char *tok;
  tok = strtok (s, delim);
  while (tok)
  {
    printf ("Thread %i : %s\n", omp_get_thread_num (), tok);
    tok = strtok (NULL, delim);
  }
  omp_unset_lock (&l); // release the lock
}
//
int main (int argc, char *argv[])
{
  if (argc != 4)
  {
    fprintf (stderr, "Usage: %s string1 string2 delim\n", argv[0]) <-
    exit (EXIT_FAILURE);
  }
  char *str1 = argv[1], *str2 = argv[2], *delim = argv[3];
  #
  #pragma omp parallel
  {
  #pragma omp single
  {
  // one task per input string
  #pragma omp task
  threadSafeParse (str1, delim);
  #
  #pragma omp task
  threadSafeParse (str2, delim);
  }
```
```

17 strtok is not reentrant as it stores a reference to the string being tokenized between successive calls.