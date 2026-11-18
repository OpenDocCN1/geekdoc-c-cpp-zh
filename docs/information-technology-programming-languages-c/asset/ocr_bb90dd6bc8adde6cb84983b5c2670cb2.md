```
// 30.5.3.3, locales
locale imbu(const locale& loc);
locale getloc() const;

// 30.5.3.5, storage
static int xalloc();
long iword(int index);
void* pword(int index);

// destructor:
virtual ~ios_base();

// 30.5.5.6, callbacks:
enum event { erase_event, imbue_event, copyfmt_event };
using event_callback = void (*)(event, ios_base&, int index);
void register_callback(event_callback fn, int index);

ios_base(const ios_base&) = delete;
ios_base& operator=(const ios_base&) = delete;

static bool sync_with_stdio(bool sync = true);

protected:
    ios_base();

private:
    static int index; // exposition only
    long* iarray; // exposition only
    void** parray; // exposition only
};
```

1 ios_base defines several member types:

+   - (1.1) — a type failure, defined as either a class derived from system_error or a synonym for a class derived from system_error;
+   - (1.2) — a class Init;
+   - (1.3) — three bitmask types, fmtflags, iostate, and openmode;
+   - (1.4) — an enumerated type, seekdir.

2 It maintains several kinds of data:

+   - (2.1) — state information that reflects the integrity of the stream buffer;
+   - (2.2) — control information that influences how to interpret (format) input sequences and how to generate (format) output sequences;
+   - (2.3) — additional information that is stored by the program for its private use.

> > 3 [Note: For the sake of exposition, the maintained data is presented here as:

+   - (3.1) — static int index, specifies the next available unique index for the integer or pointer arrays maintained for the private use of the program, initialized to an unspecified value;
+   - (3.2) — long* iarray, points to the first element of an arbitrary-length long array maintained for the private use of the program;
+   - (3.3) — void** parray, points to the first element of an arbitrary-length pointer array maintained for the