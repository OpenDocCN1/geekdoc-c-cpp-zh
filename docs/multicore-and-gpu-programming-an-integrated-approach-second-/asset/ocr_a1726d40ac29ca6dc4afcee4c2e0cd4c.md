• Copying data to global memory (line 179) and back (line 189): the input data are split into DEVICEMEMSIZE-sized subblocks and transferred to the device.
• Calculating the grid configuration (line 182) based on the specified threads-per-block value and the number of data blocks to be encrypted (line 175). There is one kernel thread assigned to each data block, hence the expression for finding the size of the grid on line 182.

# Listing 6.54: Host code for launching the AES encryption kernel. The nearly identical decryption-related parts are not shown.

```
132 // File : AES_MPI/rijndael_host.cu
133 //
134 // Host-side copies of the arrays used in key expansion.
135 // Identifiers are the same as in the AES_MPI/rijndael_device.cu <- file, but there is no naming conflict as the arrays are declared <- as static
136 static const u32 Te4[256] =
137 {
138 0x63636363u, 0x7c7c7c7cu, 0x77777777u, 0x7b7b7b7bu, ... };
139 static const u32 Td0[256] =
140 { 0x51f4a750u, 0x7e416553u, 0x1a17a4c3u, 0x3a275e96u, ... };
141 ...
142 ...
143 ...
144 // Expands the encryption key and returns the number of rounds for <- the given key size
145 int rijndaelSetupEncrypt(u32 *rk, const u8 *key, int keybits)
146 {
147 // This function in not shown here as it is identical to the one <- provided by the reference implementation
148 ...
149 }
150 ...
151 const int DEVICEMEMSIZE=(1<<24); // 16 MiB
152 u32 *d_buffer=NULL;
153 extern __constant__ u32 d_rk[KEYLENGTH(256)]; // externally defined <- symbol, allocated in device constant memory
154 ...
155 // Host FE function responsible for calling the device
156 // Setups the grid of blocks and calls the kernel
157 // N is the size of the plaintext in bytes and it should be a <- multiple of 16
158 void rijndaelEncryptFE(const u32 *rk, int keybits, unsigned char *<- plaintext, unsigned char *ciphertext, int N, int thrPerBlock<- <- =256)
159 {
160 if(d_buffer == NULL)
```