```
call_once(mOnceFlag, &Data::init, this);
// Do work
cout << "*Work* " << endl;
}
protected:
void init()
{
cout << "init()" << endl;
mMemory = new char[24];
mutable once_flag mOnceFlag;
mutable char* mMemory;
};
int main()
{
cout.sync_with_stdio(true); // Make sure cout is thread-safe
Data d;
thread t1(ref(d));
thread t2(ref(d));
thread t3(ref(d));
t1.join();
t2.join();
t3.join();
return 0;
}
```

Code snippet from mutex/call_once.cpp

The output of this code is as follows:

```
init()
Work
Work
Work
```

The example omits the code for deallocation of the memory. Of course, in this example, you could also allocate the memory for mMemory in the constructor of the Data class. It is done using the init() method to demonstrate the use of call_once().

# Mutex Usage Examples

# Thread-Safe Writing to Streams

Earlier in this chapter, in the section about threads, you saw an example with a class called Counter. That example mentioned that C++ streams are thread-safe when you call sync_with_stdio(true), but the output from different threads can still be interleaved. To solve this issue, you can use a mutual exclusion object to make sure that only one thread at a time is reading/writing to the stream object.

The following example synchronizes all accesses to cout in the Counter class. For this, a static mutex object is added to the class. It should be static, because all instances of the class should use