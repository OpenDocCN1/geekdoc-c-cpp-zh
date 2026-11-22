```
```c
// Check for correct argument count
if(argc != 2) {
    printf("Usage: %s filename\n", argv[0]);
    return 1;
}

// Open file
file = fopen(argv[1], "rb");
if (!file) {
    printf("Unable to open file %s", argv[1]);
    return 1;
}

// Get file length
fseek(file, 0, SEEK_END);
fileLen=ftell(file);
fseek(file, 0, SEEK_SET);

// Allocate memory
buffer=(uint8_t *)malloc(fileLen+1);
if (!buffer) {
    fprintf(stderr, "Memory error!");
    fclose(file);
    return 1;
}

// Read file contents into buffer
fread(buffer, fileLen, 1, file);
fclose(file);

// compute the hash
md5(buffer, fileLen, result);

// print it
printf("Hash: ");
for (int i = 0; i < 16; i++)
```
```