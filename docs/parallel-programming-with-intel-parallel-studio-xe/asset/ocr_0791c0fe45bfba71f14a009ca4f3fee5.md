```
162: }
163:
164: arrb:aligned_free( X2hits );
165: arrb:aligned_free( Y2hits );
166: }
167:
168: /*==============================================================*
169: void fitTracksArBBentry( i32 vSize, TracksArBB<FTYPE> > vTracksArBB,
170: StationsArBB<FTYPE> vStationsArBB,
171: dense array<FTYPE, 6> > vtT,
172: dense array<FTYPE, 13> > vtC )
173: {
174: // create a FieldRegion class instance
175: FieldRegionArBB<FTYPE> magFieldArBB( vSize );
176: // create an ArBB index type
177: usize j;
178: use j;
179:
180: // ------------------------------------------------------------
181: // Repeat 100 times the call to the
182: // Kalman filter Track filter
183: // for( j = (usize)0, j < Ntimes, j ++ )
184: {
185: fitArBB( vTracksArBB, vStationsArBB, magFieldArBB, vtT, vtC );
186: //_end_for;
187: }
188:
189: // ------------------------------------------------------------
190: // Extrapolate to start of tracks as in serial version
191: // define local matrices of dense containers
192: dense<FTYPE> T[6];
193: dense<FTYPE> C[15];
194: // load T with contents of vtT
195: T[0] = vtT.get<FTYPE, 0>();
196: T[1] = vtT.get<FTYPE, 1>();
197: T[2] = vtT.get<FTYPE, 2>();
198: T[3] = vtT.get<FTYPE, 3>();
199: T[4] = vtT.get<FTYPE, 4>();
200: T[5] = vtT.get<FTYPE, 5>();
201: // load C with contents of vtC
202: C[0] = vtc.get<FTYPE, 0>();
203: C[1] = vtc.get<FTYPE, 1>();
204: C[2] = vtc.get<FTYPE, 2>();
205: C[3] = vtc.get<FTYPE, 3>();
206: C[4] = vtc.get<FTYPE, 4>();
207: C[5] = vtc.get<FTYPE, 5>();
208: C[6] = vtc.get<FTYPE, 6>();
209: C[7] = vtc.get<FTYPE, 7>();
210: C[8] = vtc.get<FTYPE, 8>();
211: C[9] = vtc.get<FTYPE, 9>();
212: C[10] = vtc.get<FTYPE, 10>();
213: C[11] = vtc.get<FTYPE, 11>();
214: C[12] = vtc.get<FTYPE, 12>();
215: C[13] = vtc.get<FTYPE, 13>();
216: C[14] = vtc.get<FTYPE, 14>();
```