+   583. V(38,E1,E1,D9), V(13,F8,F8,E8), V(B3,98,98,2B),
+   V(33,11,11,22), \
+   584. V(BB,69,69,D2), V(70,D9,D9,A9), V(89,8E,8E,07),
+   V(A7,94,94,33), \
+   585. V(B6,9B,9B,2D), V(22,1E,1E,3C), V(92,87,87,15),
+   V(20,E9,E9,C9), \
+   586. V(49,CE,CE,87), V(FF,55,55,AA), V(78,28,28,50),
+   V(7A,DF,DF,A5), \
+   587. V(8F,8C,8C,03), V(F8,A1,A1,59), V(80,89,89,09),
+   V(17,0D,0D,1A), \
+   588. V(DA,BF,BF,65), V(31,E6,E6,D7), V(C6,42,42,84),
+   V(B8,68,68,D0), \
+   589. V(C3,41,41,82), V(B0,99,99,29), V(77,2D,2D,5A),
+   V(11,0F,0F,1E), \
+   590. V(CB,B0,B0,7B), V(FC,54,54,A8), V(D6,BB,BB,6D),
+   V(3A,16,16,2C)

```
#define V(a,b,c,d) 0x##a##b##d##c##d
constant uint glob_FT0[256] = {FT};
#undef V

#define V(a,b,c,d) 0x##b##b##c##d##a
constant uint glob_FT1[256] = {FT};
#undef V

#define V(a,b,c,d) 0x##c##c##d##a##b
constant uint glob_FT2[256] = {FT};
#undef V

#define V(a,b,c,d) 0x##d##d##a##b##c
constant uint glob_FT3[256] = {FT};
#undef V
#undef FT

#define AES_FROUND(X0,X1,X2,X3,X4,Y0,Y1,Y2,Y3) {
X0 = *RK++ ^ FT0[(Y0) & 0xFF] ^
PT1[(Y1 >> 8) & 0xFF] ^
FT2[(Y2 >> 16) & 0xFF] ^
PT3[(Y3 >> 24) & 0xFF]; ^
X1 = *RK++ ^ FT0[(Y1) & 0xFF] ^
PT1[(Y2 >> 8) & 0xFF] ^
FT2[(Y3 >> 16) & 0xFF] ^
PT3[(Y0 >> 24) & 0xFF]; ^
X2 = *RK++ ^ FT0[(Y2) & 0xFF] ^
PT1[(Y3 >> 8) & 0xFF] ^
```