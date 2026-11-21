```
};

};

// Simulates an asynchronous file read operation using a coroutine

AsyncRead async_read_file(const std::string& filename) {
    std::ifstream file(filename);

    if (!file.is_open()) {
        co_return "Error: Could not open file";
    }

    std::string content((std::istreambuf_iterator<char>(file)),
                         std::istreambuf_iterator<char>());

    co_return content;
}

// Coroutine-aware function that waits for asynchronous I/O without
blocking
```