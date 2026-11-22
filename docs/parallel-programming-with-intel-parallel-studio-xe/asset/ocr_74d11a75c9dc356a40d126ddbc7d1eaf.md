# ARBB VERSION

```
// Note 'U' is a template parameter and becomes an ArBB floating point type
//for ( i = 1, i != 0, i-- ) {
U z0 = ss.z(i);
d z1 = ss.z(i);
ss.field( i, T[0] - T[2] * d z, T[1] - T[3] * d z, H0 );
ss.field( i, ts.hitsX2.row( i ), ts.hitsY2.row( i ), HH );
combineArBB<U>( HH, w, H0 );
//! note: FieldRegionArBB f sets values here, needn't pass parameters
f.set( H0, z0, H1, z2, z2 );
extrapolateALightArBB2b<U>( T, C, ss.zhit[ i ], gp0, f );
addMaterialArBB( ts, ss, i, gp0, T, C );
filterArBB( ts, ss, xInfo, ts.hitsX2.row( i ), w, T, C );
filterArBB( ts, ss, yInfo, ts.hitsY2.row( i ), w, T, C );
for( int j = 0; j < 3; j++ ) {
  H2[j] = H1[j];
  H1[j] = H0[j];
}
z2 = z1;
z1 = z0;
} _end_for;
```

# Changing to Structure of Arrays

One of the changes made in the project was how data structures are used. In the original project there were a number of places where a data structure was held as an array of structures (AoS); these were changed to structures of arrays (SoA). Actually, ArBB automatically transforms each AoS to an SoA, but relying on the automatic transformation has some associated penalties:

+   - Host pointers cannot be aliased in a relaxed safety model.
+   - De-interleaving/interleaving needs to happen (“copy-in,” “copy-out”) explicitly/implicitly.
+   - Explicit control for transfer and control of memory “mirror space” is often a must.

Figure 15-9 shows by using an AoS rather than an AoS, the layout in memory of the data elements is contiguous. The user-defined type whatever_udt has two member items, m_index and m_value. If the ARBB dense container is declared using the class whatever_udt, it looks like an AoS — the dense container data being equivalent to an array, and the class whatever_udt being the structure. If you look at the layout in memory, you will see that to access a series of, say, three m_index values, the address locations are not next to each other.

To get optimal performance, it is much better to restructure the class to be like a structure of arrays.