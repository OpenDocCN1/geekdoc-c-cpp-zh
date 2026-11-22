```
LISTING 15-7 (continued)

217: // Call extrapolation function within the filter
218: extrapolateLightArBB( T, c_vTracksArBB.MC_x, T[4], magFieldArBB );
219:
220: // Reload vT with new contents of T
221: vtT.set<0>( T[0] );
222: vtT.set<1>( T[1] );
223: vtT.set<2>( T[2] );
224: vtT.set<3>( T[3] );
225: vtT.set<4>( T[4] );
226: vtT.set<5>( T[5] );
227:
228: // Reload vTC with new contents of C
229: vtC.set<0>( C[0] );
230: vtC.set<1>( C[1] );
231: vtC.set<2>( C[2] );
232: vtC.set<3>( C[3] );
233: vtC.set<4>( C[4] );
234: vtC.set<5>( C[5] );
235: vtC.set<6>( C[6] );
236: vtC.set<7>( C[7] );
237: vtC.set<8>( C[8] );
238: vtC.set<9>( C[9] );
239: vtC.set<10>( C[10] );
240: vtC.set<11>( C[11] );
241: vtC.set<12>( C[12] );
242: vtC.set<13>( C[13] );
243: vtC.set<14>( C[14] );
244: }
```

# SUMMARY

This case study was used as an introduction to ArBB. Starting with a serial version of the track-fitting application, the program was altered in many steps before finally producing a parallel version.

ArBB is an excellent parallelism tool for programs that are heavily data-centric. Its containers, pseudo data objects that can be bound to existing C/C++ data, allow calculations through the use of simple mathematical operators between them. The ArBB libraries overlay complex operations between arrays and matrices (even of different sizes) as if they were single variables.