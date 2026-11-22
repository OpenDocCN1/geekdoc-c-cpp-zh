```
template<AESKeyLength KL, OperationMode M>
class AESOpenCLContext {
public:
	AESOpenCLContext (ArrayRef<const uint8_t> Key) ;

void encrypt (AESOpenCLBase &OpenCLctx,
		ArrayRef<const uint8_t> In, ArrayRef<uint8_t>
		Out) ;
void decrypt (AESOpenCLBase &OpenCLctx,
		ArrayRef<const uint8_t> In, ArrayRef<uint8_t>
		Out) ;
};
```

The key idea of the AESOpenCLContext class is to provide a proper boxing to bind the key schedule action, and the instantiation of a properly sized expanded key array, depending on the user key length.

In particular, the corresponding specialization for CTR mode is:

```
template<AESKeyLength KL>
class AESOpenCLContext<KL, OM_CTR> {
public:
	AESOpenCLContext (ArrayRef<const uint8_t> Key) {
	computeKeySchedule (Key) ;
	}
	void encrypt (AESOpenCLBase &OpenCLctx,
		ArrayRef<const uint8_t> In,
		ArrayRef<uint8_t> Out) {
		AESOpenCLModeTraits<OM_CTR>::encrypt (OpenCLctx, In,
			Out, RoundKeys) ;
	}
	void decrypt (AESOpenCLBase &OpenCLctx,
		ArrayRef<const uint8_t> In,
		ArrayRef<uint8_t> Out) {
		AESOpenCLModeTraits<OM_CTR>::decrypt (OpenCLctx, In,
			Out, RoundKeys) ;
	}
	private:
	void computeKeySchedule (ArrayRef<const uint8_t> Key) ;
	uint32_t RoundKeys [AESParams<KL>::RoundKeysWords] ;
	};
```

The above specialization binds effectively the mode of operation to be the counter one, while retaining as a template parameter the AES