# Case 5: Fissioning

The last technique we could employ, before a full-blown change of the underlying algorithm, is fissioning, i.e., splitting the loop body into two loops, a parallelizable one and a sequential one. The latter is obviously the holding place of the computations whose dependences force a sequential computation. An example that requires this treatment is shown in Listing 8.17.

```
Listing 8.17: Sequential code with a flow dependence that requires fissioning.
```
s = b[ 0 ];
for ( int i = 1; i < N; i++ )
{
    a[ i ] = a [ i ] + a [ i - 1 ]; // S1
    s = s + b[ i ];
}
```
```

S1 introduces a loop-carried flow dependence that can be partially treated by splitting the loop in two, as shown in Listing 8.18:

```
Listing 8.18: Split up version of Listing 8.17 that can be partially parallelized.
```
// sequential part
for ( int i = 1; i < N; i++ )
    a[ i ] = a [ i - 1 ] + a [ i - 1 ];

// parallel part
s = b[ 0 ];
#pragma omp parallel for reduction(+: s)
for ( int i = 1; i < N; i++ )
    s = s + b[ i ];
```
```

Actually, in the above code the first loop constitutes a prefix-sum or scan calculation that can also be parallelized, but not using just an OpenMP parallel for directive! A reduction is a special case of a prefix-sum operation. More details are covered in Section 10.4.4.

# Case 6: Algorithm change

It is an oddity that a simple example that is usually reserved as an introduction to recursion can also serve as an example of a code that cannot be parallelized. The following code, which computes all the Fibonacci terms up to N, contains two loop-carried flow dependencies:

```
```
for ( int i = 2 ; i < N; i++ )
{
    F[ i ] = F[ i - 1 ] + F[ i - 2 ];
}
```
```

We could rewrite the code as:

```
```
for ( int i = 2 ; i < N; i++ )
{
    int x = F[ i - 2 ]; // S1
```
```