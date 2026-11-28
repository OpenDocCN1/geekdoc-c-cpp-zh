```
protected:
// insert new characters into the buffer
virtual int_type underflow () {
    // is read position end of buffer?
    if (gptr() == egptr()) {
        return traits_type::to_int_type(*gptr());
    }

// process size of putback area
// - use number of characters read
// - but at most four
int numPutback;
numPutback = gptr() - eback();
if (numPutback > 4) {
    numPutback = 4;
}

// copy up to four characters previously read into
// the putback buffer (area of first four characters)
std::memmove (buffer+(4-numPutback), gptr()-numPutback,
              numPutback);

// read new characters
int num;
num = read (0, buffer+4, bufferSize-4);
if (num < 0) {
    // ERROR or EOF
    return EOF;
}

// reset buffer pointers
setg (buffer+(4-numPutback), // beginning of putback area
      buffer+4,              // read position
      buffer+4+num);         // end of buffer

// return next character
return traits_type::to_int_type(*gptr());
};
```

The constructor initializes all pointers so that the buffer is completely empty (Figure 15.6). If a character is read from this stream buffer, the function underflow() is called. This function, always used by this stream buffer to read the next characters, starts by checking for read characters in the