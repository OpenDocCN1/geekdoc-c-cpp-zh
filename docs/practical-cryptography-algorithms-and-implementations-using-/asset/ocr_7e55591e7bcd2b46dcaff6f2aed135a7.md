The code employs a similar structure to that seen in the first example in Section 13.3.3. The main difference lies in the use of an external source file for the AES kernels. As mentioned above, this is the recommended style for all but the simplest kernels. It is left as a simple exercise for the reader to add a second

```
AESOpenCLBase (std::string platform,
std::string device, OperationMode M)
```

to delegate the selection of the platform and device to the caller. The implementation of encryption and decryption, depending on the mode of operation, is obtained by specializing the AESOpenCLModeTraits trait:

```
template<OperationMode M>
class AESOpenCLModeTraits {
public:
    static void encrypt (AESOpenCLBase &OpenCLCtx,
                         ArrayRef<const uint8_t> In,
                         ArrayRef<uint8_t> Out,
                         ArrayRef<const uint32_t> RoundKeys);
    static void decrypt (AESOpenCLBase &OpenCLCtx,
                         ArrayRef<const uint8_t> In,
                         ArrayRef<uint8_t> Out,
                         ArrayRef<const uint32_t> RoundKeys);
};
```

The AESOpenCLModeTraits trait has two static methods that are to be specialized providing the encryption and decryption implementations for the proper mode of operation. ArrayRef is a C++ wrapper for a generic array. In particular, the code below implements the specialized trait for CTR mode:

```
template<>
class AESOpenCLModeTraits<OM_CTR> {
public:
    static void encrypt (AESOpenCLBase &OpenCLCtx,
                         ArrayRef<const uint8_t> In,
                         ArrayRef<uint8_t> Out,
                         ArrayRef<const uint32_t> RoundKeys) {
        unsigned NBlocks = In.size() / BlockSize - 1;
        assert (NBlocks > 0);
```