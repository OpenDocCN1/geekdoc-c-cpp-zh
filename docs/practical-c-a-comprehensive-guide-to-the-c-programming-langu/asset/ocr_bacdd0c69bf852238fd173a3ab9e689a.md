# 3.10.8.1 DECOMPRESSING A ZIP FILE

Here's an example of how to decompress a ZIP file using minizip:

C:

```
```c
#include <stdio.h>
#include <unzip.h>
#define CHUNK 16384
int main() {
    unzFile *zipfile = unzOpen("example.zip");
    if (zipfile == NULL) {
        fprintf(stderr, "Failed to open ZIP file\n");
        return 1;
    }

    int ret = unzGoToFirstFile(zipfile);
    while (ret == UNZ_OK) {
        char filename[256];
        unz_file_info fileinfo;
        unzGetCurrentFileInfo(zipfile, &fileinfo, filename, sizeof(filename), NULL, 0, NULL, 0);
        ret = unzOpenCurrentFile(zipfile);
        if (ret != UNZ_OK) {
            fprintf(stderr, "Failed to open file inside ZIP\n");
            unzClose(zipfile);
            return 1;
        }
    }
}
```
```