
```cpp
std::cout << "Input: " << In << std::endl;
Cipher.encrypt(In, Out);
std::cout << "Encryption output: " << Out << std::endl;
Cipher.decrypt(In, Out);
std::cout << "Decryption output: " << Out << std::endl;
} catch (cl::Error error) {
std::cout << "Error: " << error.what();
std::cout << "(" << error.err() << ")" << std::endl;
}
return 0;
}
```

The main function encrypts a plaintext, initially contained in buf, saving the ciphertext on the same memory region (thus In and Out are set to point to the same address, buf), and then decrypts the freshly encrypted ciphertext. There is no need to swap In and Out, as they point to the same region of memory, with the only difference being that In must be used as input, since it is marked as constant.
The error handling strategies are the same as those applied in Section 13.3.3.

## 13.5 Implementation

```cpp
//aes_opencl.cpp
#include "aes_opencl.h"
#include <cassert>
#include <cstring>
#include <fstream>
#include <iostream>
#include <iterator>
#include <vector>

using namespace AES;

const uint8_t AES::SBox[256] = {
0x63, 0x7C, 0x77, 0x7B, 0xF2, 0x6B, 0x6F, 0xC5,
0x30, 0x01, 0x67, 0x2B, 0xFE, 0xD7, 0xAB, 0x76,
0xCA, 0x82, 0xC9, 0x7D, 0xFA, 0x59, 0x47, 0xF0,
0xAD, 0xD4, 0xA2, 0xAF, 0x9C, 0xA4, 0x72, 0xC0,
0xB7, 0xFD, 0x93, 0x26, 0x36, 0x3C, 0x3F, 0xF7,
0x34, 0xA5, 0xE5, 0xF1, 0x71, 0xD8, 0x31, 0x15,
0x04, 0xC7, 0x23, 0xC3, 0x18, 0x96, 0x05, 0x9A,
0x07, 0x12, 0x80, 0xE2, 0xEB, 0x27, 0xB2, 0x75,
0x09, 0x83, 0x2C, 0x1A, 0x1B, 0x6E, 0x5A, 0xA0,
0x52, 0x3B, 0xD6, 0xB3, 0x29, 0xE3, 0x2F, 0x84,
0x53, 0xD1, 0x00, 0xED, 0x20, 0xFC, 0xB1, 0x5B,
0x6A, 0xCB, 0xBE, 0x39, 0x4A, 0x4C, 0x58, 0xCF,
0xD0, 0xEF, 0xAA, 0xFB, 0x43, 0x4D, 0x33, 0x85,
0x45, 0xF9, 0x02, 0x7F, 0x50, 0x3C, 0x9F, 0xA8,
0x51, 0xA3, 0x40, 0x8F, 0x92, 0x9D, 0x38, 0xF5,
0xBC, 0xB6, 0xDA, 0x21, 0x10, 0xFF, 0xF3, 0xD2,
0xCD, 0x0C, 0x13, 0xEC, 0x5F, 0x97, 0x44, 0x17,
0xC4, 0xA7, 0x7E, 0x3D, 0x64, 0x5D, 0x19, 0x73,
0x60, 0x81, 0x4F, 0xDC, 0x22, 0x2A, 0x90, 0x88,
0x46, 0xEE, 0xB8, 0x14, 0xDE, 0x5E, 0x0B, 0xDB,
0xE0, 0x32, 0x3A, 0x0A, 0x49, 0x06, 0x24, 0x5C,
0xC2, 0xD3, 0xAC, 0x62, 0x91, 0x95, 0xE4, 0x79,
0xE7, 0xC8, 0x37, 0x6D, 0x8D, 0xD5, 0x4E, 0xA9,
0x6C, 0x56, 0xF4, 0xEA, 0x65, 0x7A, 0xAE, 0x08,
0xBA, 0x78, 0x25, 0x2E, 0x1C, 0xA6, 0xB4, 0xC6,
0xE8, 0xDD, 0x74, 0x1F, 0x4B, 0xBD, 0x8B, 0x8A,
0x70, 0x3E, 0xB5, 0x66, 0x48, 0x03, 0xF6, 0x0E,
0x61, 0x35, 0x57, 0xB9, 0x86, 0xC1, 0x1D, 0x9E,
0xE1, 0xF8, 0x98, 0x11, 0x69, 0xD9, 0x8E, 0x94,
0x9B, 0x1E, 0x87, 0xE9, 0xCE, 0x55, 0x28, 0xDF,
0x8C, 0xA1, 0x89, 0x0D, 0xBF, 0xE6, 0x42, 0x68,
0x41, 0x99, 0x2D, 0x0F, 0xB0, 0x54, 0xBB, 0x16
};

const uint32_t AES::Rcon[10] = {
0x00000001, 0x00000002, 0x00000004, 0x00000008,
0x00000010, 0x00000020, 0x00000040, 0x00000080,
0x0000001B, 0x00000036
};
void AES::OpenCLBase::initDevice() {
std::vector<cl::Platform> platforms;
cl::Platform::get(&platforms);

assert(!platforms.empty());

std::vector<cl::Device> devices;
platforms.back().getDevices(CL_DEVICE_TYPE_ALL,
&devices);
assert(!devices.empty());

Ctx = cl::Context(devices);
Dev = devices.front();
Queue = cl::CommandQueue(Ctx, Dev);

std::ifstream in("aes_kernel.cl");
std::istreambuf_iterator<char> it(in);
std::string src(it, std::istreambuf_iterator<char>());

Prog = cl::Program(Ctx, src, true);
}

void ABSOpenCLModeTraits<OM_CTR>::encrypt(AESOpenCLBase &OpenCLCtx,
ArrayRef<const uint8_t> In,
ArrayRef<const uint8_t> Out,
ArrayRef<const uint8_t> RoundKeys) {
/* In CTR mode, both 'In' and 'Out' contain
the IV in the first 16 bytes. */
unsigned NBlocks = In.size() / BlockSize - 1;
assert(NBlocks > 0);

cl::Context &Ctx = OpenCLCtx.Ctx;
cl::Program &Prog = OpenCLCtx.Prog;
cl::CommandQueue &Queue = OpenCLCtx.Queue;

cl::Buffer Buf(Ctx, CL_MEM_READ_WRITE | CL_MEM_
In.sizeInBytes(), In.ptr());
cl::Buffer KeyBuf(Ctx, CL_MEM_READ_ONLY | CL_MEM_
RoundKeys.sizeInBytes(), RoundKeys.ptr());

cl_uint NR = RoundKeys.size() / 4 - 1;

cl::Kernel K(Prog, "aes_ctr_mode");
K.setArg<cl::Buffer>(0, Buf);
K.setArg<cl::Buffer>(1, KeyBuf);
K.setArg<cl::int>(2, NR);

cl::NDRange GR(NBlocks);
Queue.enqueueNDRangeKernel(K, cl::NullRange,
GR),
Queue.enqueueReadBuffer(Buf, CL_TRUE, 0,
Out.sizeInBytes(), Out.ptr());
Queue.finish();
}
int main(int argc, char *argv[]) {
uint8_t key[16] = {0x2b, 0x7e, 0x15, 0x16, 0x28,
0xae, 0xd2, 0xa6, 0xab,
0xab, 0xf7, 0x15, 0x88, 0x09, 0xcf,
0x4f, 0x3c};
uint8_t buf[112] = {0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x00, 0x00, 0x00, 0x00, 0x00, 0x00,
0x32, 0x43, 0xf6, 0xa8, 0x88, 0x55,
0x30, 0x8d,
0x31, 0x31, 0x31, 0x98, 0xa2, 0x2e, 0x37,
0x07, 0x34,
0x31, 0x31, 0x31, 0x98, 0xa2, 0x2e, 0x37,
0x07, 0x34,
0x32, 0x43, 0xf6, 0xa8, 0x88, 0x55,
0x30, 0x8d,
0x32, 0x43, 0xf6, 0xa8, 0x88, 0x55,
0x30, 0x8d,
0x31, 0x31, 0x31, 0x98, 0xa2, 0x2e, 0x37,
0x07, 0x34,
0x31, 0x31, 0x31, 0x98, 0xa2, 0x2e, 0x37,
0x07, 0x34,
0x32, 0x43, 0xf6, 0xa8, 0x88, 0x55,
0x30, 0x8d,
try {
AESOpenCL<AES_128, OM_CTR> Cipher(key);
ArrayRef<const uint8_t> In(buf, 112);
ArrayRef<uint8_t> Out(buf, 112);
std::cout << "Input: " << In << "\n";
Cipher.encrypt(In, Out);
std::cout << "Encryption output: " << Out
<< "\n";
Cipher.decrypt(In, Out);
std::cout << "Decryption output: " << Out
<< "\n";
} catch (cl::Error error) {
std::cout << "Error: " << error.what();
std::cout << "(" << error.err() << ")" <<
std::endl;
}
return 0;
}
//aes_opencl.h
#ifndef AES_OPENCL_H
#define AES_OPENCL_H
#define __CL_ENABLE_EXCEPTIONS
#include <CL/cl.hpp>
#include <cstdint>
#include <iostream>
#include <iomanip>
#include <ostream>
template<typename ElemTy>
class ArrayRef {
public:
typedef ElemTy *iterator;
public:
ArrayRef(ElemTy *ptr, size_t len) :
Ptr(ptr), Length(len) {}
template<size_t N>
ArrayRef(ElemTy (&arr)[N]) : Ptr(arr),
Length(N) {}
ArrayRef &operator = (const ArrayRef &A) {
Ptr = A.Ptr;
Length = A.Length;
return *this;
}


iterator begin() const {return Ptr;}
iterator end() const {return Ptr + Length;}

Elem& operator[](size_t I) const {return
Ptr[I];}
ElemTy *data() const {return Ptr;}
size_t size() const {return Length;}

size_t sizeInBytes() const {return Length *
sizeof( ElemTy );}
void *ptr() const {return (void*)Ptr;}
private:
ElemTy *Ptr;
size_t Length;
};

template<typename ElemTy>
struct ValuePrintTraits {
static void print(std::ostream &OS, const
ElemTy &V);

template<typename ElemTy>
struct ValuePrintTraits<const ElemTy> {
static void print(std::ostream &OS, const ElemTy &V) {
ValuePrintTraits<ElemTy>::print(OS, V);
}
}

template<>
struct ValuePrintTraits<uint32_t> {
static void print(std::ostream &OS,
uint32_t V) {
V = ((uint8_t)(V) << 24) |
((uint8_t)(V >> 8) << 16) |
((uint8_t)(V >> 16) << 8) |
OS << std::setw(8) << std::setfill('0') <<
std::hex << V;
}
template<>
struct ValuePrintTraits<uint8_t> {
static void print(std::ostream &OS, uint8_t V)
{
    OS << std::setw(2) << std::setfill('0');
    OS << std::hex << (uint16_t)V;
}
template<typename ElemTy>
std::ostream &operator<<(std::ostream &OS,
    ArrayRef<ElemTy> A) {
    for (auto I = A.begin(), E = A.end(); I != E; ++I)
        ValuePrintTraits<ElemTy>::print(OS, *I);
    return OS;
}

enum OperationMode {
    OM_ECB,
    OM_CBC,
    OM_CTR,
    OM_AES_GCM
};

namespace AES {
    extern const uint8_t SBox[256];
    extern const uint32_t Rcon[10];

    /* TBox and/or reverse TBox should be added here
    (e.g. key schedule computation for decryption
    on ECB or CBC modes). */

    const unsigned BlockSize = 16;
    enum AESKeyLength {AES_128, AES_192, AES_256};
    template<AESKeyLength KL>
    struct AESParams;

    template<> struct AESParams<AES_128> {
        static const unsigned Rounds = 10;
        static const unsigned RoundKeysWords = 44;
    };

    template<> struct AESParams<AES_192> {
        static const unsigned Rounds = 12;
```
