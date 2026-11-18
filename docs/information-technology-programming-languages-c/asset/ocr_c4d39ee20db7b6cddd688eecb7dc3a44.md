variable parameter list of the function definition (the one just before the ...).219 If the parameter parmN is a pack expansion (17.5.3) or an entity resulting from a lambda capture (8.1.5), the program is ill-formed, no diagnostic required. If the parameter parmN is of a reference type, or of a type that is not compatible with the type that results when passing an argument for which there is no parameter, the behavior is undefined.

SEE ALSO: ISO C 7.16.11

# 21.10.2 Header <csetjmp> synopsis [csetjmp.syn]

```
namespace std {
    using jmp_buf = see below;
    [[noreturn]] void longjmp(jmp_buf env, int val);
}
```

```
#define setjmp(env) see below
```

+   1 The contents of the header <csetjmp> are the same as the C standard library header <setjmp.h>.

+   2 The function signature longjmp(jmp_buf jbuf, int val) has more restricted behavior in this document. A setjmp/longjmp call pair has undefined behavior if replacing the setjmp and longjmp by catch and throw would invoke any non-trivial destructors for any automatic objects.

See also: ISO C 7.13

# 21.10.3 Header <csignal> synopsis [csignal.syn]

```
namespace std {
    using sig_atomic_t = see below;

// 21.10.4, signal handlers
extern "C" using signal-handler = void(int); // exposition only
signal-handler* signal(int sig, signal-handler* func);
int raise(int sig);
}
```

```
#define SIG_DFL see below
#define SIG_ERR see below
#define SIG_IGN see below
#define SIGABRT see below
#define SIGFPE see below
#define SIGILL see below
#define SIGINT see below
#define SIGSEGV see below
#define SIGTERM see below
```

+   1 The contents of the header <csignal> are the same as the C standard library header <signal.h>.

# 21.10.4 Signal handlers [support.signal]

+   1 A call to the function signal synchronizes with any resulting invocation of the signal handler so installed.

+   2 A plain lock-free atomic operation is an invocation of a function f from Clause 32, such that:

+   (2.1) — f is the function atomic_is_lock_free(), or
+   (2.2) — f is the member function is_lock_free(), or
+   (2.3) — f is a non-static member function invoked on an object A, such that A.is_lock_free() yields true, or
+   (2.4) — f is a non-member function, and for every pointer-to-atomic argument A passed to f, atomic_is_-

219) Note that va_start is required to work as specified even if unary operator& is overloaded for the type of parmN.