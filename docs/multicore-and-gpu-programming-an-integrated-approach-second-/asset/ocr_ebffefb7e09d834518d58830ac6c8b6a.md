```
#define RESHUFFLE(i) ((((i & 0xFF) << 24) |\
    ((i & 0xFF00) << 8) | \
    ((i & 0xFF0000) >> 8) | \
    ((i & 0xFF000000) >> 24 ))
//==========================================================
__global__ void rijndaelGPUEncrypt (int rounds, u32 * data, int N)
{
    u32 s0, s1, s2, s3, t0, t1, t2, t3;
    const u32 *rk = d_rk;    // to avoid changing d_rk in the <-
    u32 aux;

    int myID = blockIdx.x * blockDim.x + threadIdx.x;
    // check if there is a block to process
    if (myID >= (N >> 4))
        return;

    int myDataIdx = myID << 2;    // *4 to offset 16 bytes

#ifdef FULL_UNROLL
    int r;
#endif /* ?FULL_UNROLL */
/*
    * map byte array block to cipher state
    * and add initial round key:
    */
    aux = data[myDataIdx];    s0 = RESHUFFLE(aux) ^ rk[0];
    aux = data[myDataIdx+1];  s1 = RESHUFFLE(aux) ^ rk[1];
    aux = data[myDataIdx+2];  s2 = RESHUFFLE(aux) ^ rk[2];
    aux = data[myDataIdx+3];  s3 = RESHUFFLE(aux) ^ rk[3];

#ifdef FULL_UNROLL
    // round 1: */
    t0 = Te0[s0 >> 24] ^ Te1[(s1 >> 16) & 0xff] ^ Te2[(s2 >> 8) & 0xff] ^
        Te3[s3 & 0xff] ^ rk[4];
    t1 = Te0[s1 >> 24] ^ Te1[(s2 >> 16) & 0xff] ^ Te2[(s3 >> 8) & 0xff] ^
        Te3[s0 & 0xff] ^ rk[5];
    t2 = Te0[s2 >> 24] ^ Te1[(s3 >> 16) & 0xff] ^ Te2[(s0 >> 8) & 0xff] ^
        Te3[s1 & 0xff] ^ rk[6];
    t3 = Te0[s3 >> 24] ^ Te1[(s0 >> 16) & 0xff] ^ Te2[(s1 >> 8) & 0xff] ^
        Te3[s2 & 0xff] ^ rk[7];
/* round 2: */
    s0 = (Te0[t0 >> 24] & 0xff000000) ^ (Te0[t1 >> 16] & 0xff) & 0->
x 0xff000000) ^ (Te0[(t2 >> 8) & 0xff] & 0x0000ff00) ^ (Te0[(t3) &
& 0xff) & 0x000000ff) ^ rk[8];
    data[myDataIdx] = RESHUFFLE(s0);
    s1 = (Te0[t1 >> 24] & 0xff000000) ^ (Te0[t2 >> 16] & 0xff) & 0->
x 0xff000000) ^ (Te0[(t3 >> 8) & 0xff] & 0x0000ff00) ^ (Te0[(t0) &
& 0xff) & 0x000000ff) ^ rk[1];
```