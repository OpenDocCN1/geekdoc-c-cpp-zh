When iovec() and pwrite() are used, references to long or void* objects are returned. These references stay valid only until the next call of iovec() or pwrite() for the corresponding stream object, or until the stream object is destroyed. Normally, the results for iovec() and pwrite() should not be saved. 18 It is assumed that the access is fast, although it is not required that the data be represented by using an array.

The function copyfmt() copies all format information (see Section 15.7.1, page 779), including the arrays accessed with iovec() and pwrite(). This may pose a problem for the objects stored with a stream using pwrite(). For example, if a value is the address of an object, the address is copied instead of the object. If you copy only the address, it may happen that if the format of one stream is changed, the format of other streams would be affected. In addition, it may be desirable that an object associated with a stream using pwrite() would be destroyed when the stream is destroyed. So, a deep copy rather than a shallow copy may be necessary for such an object.

A callback mechanism is defined by ios_base to support such behavior as making a deep copy if necessary or deleting an object when destroying a stream. The function register_callback() can be used to register a function that is called if certain operations are performed on the ios_base object. It is declared as follows:

```
namespace std {
class ios_base {
public:
// kinds of callback events
enum event { erase_event, imbue_event, copyfmt_event };
// type of callbacks
typedef void (*event_callback)(event e, ios_base& strm,
int arg);
// function to register callbacks
void register_callback(event_callback cb, int arg);
...
};
};
```

The function register_callback() takes a function pointer as the first argument and an int argument as the second. The int argument is passed as the third argument when a registered function is called and can, for example, be used to identify an index for pwrite() to signal which member of the array has to be processed. The argument strm that is passed to the callback function is the ios_base object that caused the call to the callback function. The argument e identifies the reason why the callback function was called. The reasons for calling the callback functions are listed in Table 15.39.

18 In general, returned pointers and references should not be saved when it is not clear that the lifetime of the object they refer to is long enough.