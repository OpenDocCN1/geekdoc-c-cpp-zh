does the corresponding postprocessing.\(^{11}\) Thus, all formatted and unformatted I/O operators and functions use a sentry object before they perform their actual processing and operate as follows:

```
sentry se(strm); // indirect pre- and postprocessing
if (se) {
    ... // the actual processing
}
```

The sentry object takes as the constructor argument the stream strm, on which the pre- and postprocessing should be done. The remaining processing then depends on the state of this object, which indicates whether the stream is OK. This state can be checked using the conversion of the sentry object to bool. For input streams, the sentry object can be constructed with an optional Boolean value that indicates whether skipping of whitespace should be avoided even though the flag skips is set:

```
sentry se(strm,true); // don't skip whitespaces during the additional processing
```

The pre- and postprocessing perform all general tasks of I/O using streams. These tasks include synchronizing several streams, checking whether the stream is OK, and skipping whitespaces, as well as possibly implementation-specific tasks. For example, in a multithreaded environment, the additional processing might be used for corresponding locking.

If an I/O operator operates directly on the stream buffer, a corresponding sentry object should be constructed first.

\(^{11}\) These classes replace the member functions that were used in former implementations of the IOStream library (ipfx(), ifx(), opfx(), and osfx()). Using the new classes ensures that the postprocessing is invoked even if the I/O is aborted with an exception.