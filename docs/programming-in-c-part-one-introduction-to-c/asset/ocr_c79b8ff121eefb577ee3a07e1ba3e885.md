```
case 's':
    source = optarg;
    break;
case 'd':
    destination = optarg;
    break;
default:
    fprintf(stderr, "Usage: utility -s source -d destination\n");
    return 1;
    }
}

// Validate source and destination
if (source == NULL || destination == NULL) {
    fprintf(stderr, "Error: Both source and destination are required.\n");
    return 1;
}

// Call utility functions based on user input
copyFile(source, destination);

return 0;
}
```

# Step 3: Implement File Operations

Now, let’s dive into the implementation of file copy and move operations. Use standard C library functions like fopen, fread, fwrite, and fclose to handle file I/O operations.

```
#include <stdio.h>

void copyFile(const char *source, const char *destination) {
    FILE *sourceFile = fopen(source, "rb");
    FILE *destinationFile = fopen(destination, "wb");

    if (sourceFile == NULL || destinationFile == NULL) {
        fprintf(stderr, "Error: Unable to open files for copying.\n");
        return;
    }
}
```