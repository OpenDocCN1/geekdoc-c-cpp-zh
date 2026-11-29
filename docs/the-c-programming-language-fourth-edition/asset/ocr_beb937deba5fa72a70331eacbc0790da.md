```
// for C++ compilers only (§15.2.5)
namespace std {
// the standard librar y is defined in namespace std (§4.1.2)
extern "C" {
// stdio functions have C linkage (§15.2.5)
#endif
/* ... */
int printf(const char*, ...);
/* ... */
#ifdef __cplusplus
}
}
// ...
using std::printf;
// make printf available in global namespace
// ...
#endif
```

That is, the actual declarations are (most likely) shared, but linkage and namespace issues must be ptg10564057

addressed to allow C and C++ to share a header. The macro __cplusplus is defined by the C++