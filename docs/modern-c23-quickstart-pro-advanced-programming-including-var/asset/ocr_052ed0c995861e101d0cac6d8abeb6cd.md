```
std::cerr << "Failed to open file with O_DIRECT" << std::endl;
return 1;
}
```

```
// Buffer size must be aligned to the file system's block size for
O_DIRECT
size_t block_size = 4096; // Assuming a 4KB block size
char* buffer;
```

```
// Allocate memory aligned to the block size
if (posix_memalign(reinterpret_cast(&buffer), block_size, block_size)
!= 0) {
std::cerr << "Failed to allocate aligned buffer" << std::endl;
close(fd);
return 1;
}
```

```
// Fill the buffer with some data
```