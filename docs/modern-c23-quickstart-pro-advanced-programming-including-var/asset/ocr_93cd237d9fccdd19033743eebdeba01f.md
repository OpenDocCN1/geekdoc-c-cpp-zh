data into a single stream.

```
#include

#include

#include

#include

// Custom stream buffer to read from two different file descriptors

class InterleavedStreamBuffer : public std::streambuf {

public:

InterleavedStreamBuffer(int fd1, int fd2)

: fd1_(fd1), fd2_(fd2), current_fd_(fd1_) {

setg(buffer_, buffer_, buffer_);

}

protected:
```