```
1	class Buffer { // Character buffer class.
2	public:
3		Buffer(int bufferSize) { // Constructor.
4			bufSize_ = bufferSize;
5			bufPtr_ = new char[bufferSize];
6		}
7		Buffer(const Buffer& buffer) { // Copy constructor.
8			bufSize_ = buffer.bufSize_;
9			bufPtr_ = new char[bufSize_];
10			for (int i = 0; i < bufSize_; ++i)
11				bufPtr_[i] = buffer.bufPtr_[i];
12		}
13		~Buffer() { // Destructor.
14			delete [] bufPtr_;
15		}
16		Buffer& operator=(const Buffer& buffer) { // Copy assignment operator.
17			if (this != &buffer) {
18				delete [] bufPtr_;
19				bufSize_ = buffer.bufSize_;
20				bufPtr_ = new char[bufSize_];
21				for (int i = 0; i < bufSize_; ++i)
22					bufPtr_[i] = buffer.bufPtr_[i];
23			}
24			return *this;
25		}
26		// ...
27	private:
28		int bufSize_; // buffer size
29		char* bufPtr_; // pointer to start of buffer
30	};
```

+   • without explicitly-provided assignment operator (i.e., with assignment operator automatically provided by compiler), memory leaks and memory corruption would result