```
```cpp
void encrypt(ArrayRef<const uint8_t> In,
    ArrayRef<uint8_t> Out) {
    Context.encrypt(*this, In, Out);
}
void decrypt(ArrayRef<const uint8_t> In,
    ArrayRef<uint8_t> Out) {
    Context.decrypt(*this, In, Out);
}
private:
    AESOpenCLContext<KL, M> Context;
};
#endif// end aes_opencl.h
//aes_kernel.cl
#include "aes_kernel_constants.h"
uint get_uint_g(global uchar *in) {
    return ((uint)in[0]) |
        ((uint)in[1] << 8) |
        ((uint)in[2] << 16) |
        ((uint)in[3] << 24);
}
uint get_uint(uchar *in) {
    return ((uint)in[0]) |
        ((uint)in[1] << 8) |
        ((uint)in[2] << 16) |
        ((uint)in[3] << 24);
}
void put_uint(uint v, uchar *out) {
    out[0] = (uchar) (v);
    out[1] = (uchar) (v >> 8);
    out[2] = (uchar) (v >> 16);
    out[3] = (uchar) (v >> 24);
}
uint get_ulong(global uchar *in) {
    return (ulong)get_uint_g(in) |
        ((ulong)get_uint_g(in + 4) << 4;
}
void put_ulong(ulong v, uchar *out) {
```
```