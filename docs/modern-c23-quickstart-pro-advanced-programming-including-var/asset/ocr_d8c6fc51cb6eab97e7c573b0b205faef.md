```
```cpp
#include // For FILE and setvbuf()

#include // For malloc()

#include // For measuring performance

void write_data(FILE* file, const char* data, size_t data_size) {
    size_t written = fwrite(data, sizeof(char), data_size, file);

    if (written != data_size) {
        std::cerr << "Failed to write all data!" << std::endl;
    }
}

int main() {
    const char* file_name = "buffer_test.txt";

    const char* data = "This is some data being written to the file.";

    size_t data_size = std::strlen(data);


// Open the file for writing
```
```