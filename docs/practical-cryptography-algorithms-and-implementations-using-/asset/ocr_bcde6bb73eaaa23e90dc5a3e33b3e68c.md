```
```
35. //Perform substitution
on xor1[48] to get
sub[32]
36. permutation();
37. //Performing
Permutation on sub[32]
to get p[32]
38. xor_two(); //xor with
32 bit L0 and f value
39. //Performing XOR
operation on
left[32],p[32] to get
xor2[32]
40. for(i = 0; i<32; i++)
left[i] = right[i];
41. //Dumping right[32]
into left[32]
42. for(i = 0; i<32; i++)
right[i] = xor2[i];
43. //Dumping xor2[32] into
right[32]
44. }
45. for(i = 0; i<32; i++) temp[i]
= right[i];//Dumping ->
>[swap32bit]
46. for(; i<64; i++) temp[i] =
left[i-32]; //
left[32],right[32] into
temp[64]
47. temp[64]
48. inverse();
//Inversing the bits of
temp[64] to get inv[8] [8]
49. /* Obtaining the Cypher-Text
into final [1000]*/
50. k = 128;
51. d = 0;
52. for(i = 0; i<8; i++) {
    for(j = 0; j<8; j++) {
        d = d+inv[i]
[j]*k;
    k = k/2;
    }
57. final[mc++] = (char)d;
58. k = 128;
59. d = 0;
```
```