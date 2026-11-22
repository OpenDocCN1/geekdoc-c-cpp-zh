```
32	M14 = _mm256_castps128_ps256(M1[1]);
33	M25 = _mm256_castps128_ps256(M2[1]);
34
35	// load upper half halves
36	M03 = _mm256_insertf128_ps(M03, M1[3], 1);
37	M14 = _mm256_insertf128_ps(M14, M1[4], 1);
38	M25 = _mm256_insertf128_ps(M25, M1[5], 1);
39
40	// everyday I'm shuffling...
41	__m256 XY = _mm256_shuffle_ps(M14, M25,
42		_MM_SHUFFLE(2,1,3,2));
43	__n256 YZ = _mm256_shuffle_ps(M03, M14,
44		_MM_SHUFFLE(1,0,2,1));
45	__n256 X = _mm256_shuffle_ps(M03, M14,
46		_MM_SHUFFLE(2,0,3,0));
47	__n256 Y = _mm256_shuffle_ps(YZ , XY ,
48		_MM_SHUFFLE(3,1,2,0));
49	__n256 Z = _mm256_shuffle_ps(YZ , M25,
50		_MM_SHUFFLE(3,0,3,1));
51
52	========================================================================
53	SDA computation
54	========================================================================
55
56	// R <= -XxXyYyZzZ
57	__n256 R = _mm256_fmadd_ps(X, X,
58		_mm256_fmadd_ps(Y, Y,
59		_mm256_mul_ps (Z, Z)));
60
61	// R <- /Sqrt(R)
62	R = _mm256_rsqrt_ps(R);
63
64	// normalize vectors
65	X = _mm256_mul_ps(X, R);
66	Y = _mm256_mul_ps(Y, R);
67	Z = _mm256_mul_ps(Z, R);
68
69	========================================================================
70	SOA2AXS: XXXXXX YYYYYY ZZZZZZZZ -> XYZXYZXYZXYZXYZXYZ
71	========================================================================
72
73	// everyday I'm shuffling...
74	__n256 RXY = _MM_SHUFFLE_ps(X,Y,
75		_MM_SHUFFLE(2,0,2,0));
76	__n256 RYZ = _mm256_shuffle_ps(Y,Z,
77		_MM_SHUFFLE(3,1,3,1));
78	__n256 RZX = _mm256_shuffle_ps(Z,X,
79		_MM_SHUFFLE(3,2,0,2));
80	__n256 R03 = _mm256_shuffle_ps(RXY, RZX,
81		_MM_SHUFFLE(2,0,2,0));
82	__n256 R14 = _mm256_shuffle_ps(RYZ, RXY,
83		_MM_SHUFFLE(3,1,2,0));
```