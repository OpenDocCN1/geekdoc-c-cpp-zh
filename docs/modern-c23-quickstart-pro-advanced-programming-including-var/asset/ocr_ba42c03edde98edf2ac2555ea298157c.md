```
```cpp
close(fd);

return 1;
}
```
```

```
```cpp
// Write data to the memory-mapped region

std::memset(mapped_memory, 0xAA, file_size);

std::cout << "Wrote to memory-mapped file using memset" <<
std::endl;
```
```

```
```cpp
// Synchronize changes to the file

if (msync(mapped_memory, file_size, MS_SYNC) == -1) {

std::cerr << "Failed to sync changes to file" << std::endl;
}
```
```

```
```cpp
// Read back the data

char* data = reinterpret_cast(mapped_memory);

std::cout << "First byte of mapped file: 0x" << std::hex << (int)
(unsigned char)data[0] << std::endl;
```
```