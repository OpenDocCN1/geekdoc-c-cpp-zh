| | | |
|---|---|---|
| **ostreambuf_iterator<C,Tr> (continued) (§iso.24.6.4)** | | |
| `p==c` | If `p.failed()` call the `ostreambuf`'s `sputc(c)` | |
| `*p` | Do nothing | |
| `++p` | Do nothing | |
| `p++` | Do nothing | |
| `p.failed()` | Has a `sputc()` on `p`'s streambuf reached `eof`? noexcept | |

# 38.7 Advice

+   [1] Define `<<` and `>>` for user-defined types with values that have meaningful textual representations; §38.1, §38.4.1, §38.4.2.
+   
+   [2] Use `cout` for normal output and `cerr` for errors; §38.1.
+   
+   [3] There are `iostreams` for ordinary characters and wide characters, and you can define an `iostream` for any kind of character; §38.1.
+   
+   [4] There are standard `iostreams` for standard I/O streams, files, and `strings`; §38.2.
+   
+   [5] Don't try to copy a file stream; §38.2.1.
+   
+   [6] Binary I/O is system specific; §38.2.1.
+   
+   [7] Remember to check that a file stream is attached to a file before using it; §38.2.1.
+   
+   [8] Prefer `ifstreams` and `ofstreams` over the generic `fstream`; §38.2.1.
+   
+   [9] Use `stringstreams` for in-memory formatting; §38.2.2.
+   
+   [10] Use exceptions to catch rare `bad()` I/O errors; §38.3.
+   
+   [11] Use the stream state `fail` to handle potentially recoverable I/O errors; §38.3.
+   
+   [12] You don't need to modify `istream` or `ostream` to add new `<<` and `>>` operators; §38.4.1.
+   
+   [13] When implementing a `iostream` primitive operation, use `sentry`; §38.4.1.
+   
+   [14] Prefer formatted input over unformatted, low-level input; §38.4.1.
+   
+   [15] Input into `strings` does not overflow; §38.4.1.
+   
+   [16] Be careful with the termination criteria when using `get()`, `getline()`, and `read()`; §38.4.1.
+   
+   [17] By default `>>` skips whitespace; §38.4.1.
+   
+   [18] You can define a `<<` (or a `>>`) so that it behaves as a virtual function based on its second operand; §38.4.2.1.
+   
+   [19] Prefer manipulators to state flags for controlling I/O; §38.4.3
+   
+   [20] Use `sync_with_stdio(true)` if you want to mix C-style and `iostream` I/O; §38.4.4.
+   
+   [21] Use `sync_with_stdio(false)` to optimize `iostreams`; §38.4.4.
+   
+   [22] Use `streams` used for interactive I/O; §38.4.4.
+   
+   [23] Use `imbue()` to make an `iostream` reflect "cultural differences" of a `locale`; §38.4.4.
+   
+   [24] `width()` specifications apply to the immediately following I/O operation only; §38.4.5.1.
+   
+   [25] `precision()` specifications apply to all following floating-point output operations; §38.4.5.1.
+   
+   [26] Floating-point format specifications (e.g., `scientific`) apply to all following floating-point output operations; §38.4.5.2.
+   
+   [27] `#include <iostream>` when using standard manipulators taking arguments; §38.4.5.2.
+   
+   [28] You hardly ever need to `flush()`; §38.4.5.2.