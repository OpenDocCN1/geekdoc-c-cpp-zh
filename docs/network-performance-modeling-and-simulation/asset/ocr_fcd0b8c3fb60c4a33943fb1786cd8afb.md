traffic distribution is described by a collection of the so-called *traffic patterns*, which are objects of type Traffic. Each traffic pattern is associated with specific message and packet types. Messages and packets belonging to different traffic patterns may have different, protocol-dependent structures. The behavior of a traffic pattern is described by a set of virtual functions and processes that can be redefined in user-created subtypes of Traffic. Libraries of traffic patterns can be built in a natural way.

# 10.3.6. Processes

A process consists of its private data area and a possibly shared code. Besides accessing its private data, a process can reference the attributes of the station owning the process, and some other variables constituting the so-called *process environment*. Processes can communicate in several ways, even if they do not belong to the same station.

A process type usually defines a number of attributes (they can be viewed as the local data area of the process), an optional setup method, and one special method defining the process code. A process type declaration has the following syntax:

```
process ptype : subtype (ftype, stype) {
    ... attributes methods ...
    setup (...) {
        ...
    };
    states (s0, s1, ... , sk);
    perform {
        ...
    };
};
```

where *ptype* is the name of the declared process type, *subtype* is a previously defined process type, *ftype* is the type of the process' *parent*, and *stype* is the type of the station owning the process. As for the other SMURPH types, *subtype* can be omitted if the new process type is derived directly from Process. The two arguments in parentheses are also optional: they can be skipped if they are not useful to the process.

A process is always created by another process which is considered its parent. Initially, before any user-defined process is created, there exists a built-in system process called Kernel. This process creates one instance of a user-supplied process named Root. The role of Root can be compared to the role of function *main* in a C (or C++) program.