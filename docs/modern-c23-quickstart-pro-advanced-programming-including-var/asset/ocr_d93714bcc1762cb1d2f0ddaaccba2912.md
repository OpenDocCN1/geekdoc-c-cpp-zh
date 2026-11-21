```
// Read data from the two files in an interleaved manner

int underflow() override {

    if (gptr() == egptr()) { // Buffer is empty

        ssize_t bytesRead = read(current_fd_, buffer_, buffer_size_);

        if (bytesRead <= 0) {

            return traits_type::eof(); // EOF or error

        }

        setg(buffer_, buffer_, buffer_ + bytesRead);

    }

    // Switch between the two file descriptors for interleaved reading

    current_fd_ = (current_fd_ == fd1_) ? fd2_ : fd1_;

}

return traits_type::to_int_type(*gptr());

}

private:
```