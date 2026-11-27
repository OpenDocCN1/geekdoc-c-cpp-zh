bool has_stem() const;

8 Returns: !stem().empty().

bool has_extension() const;

9 Returns: !extension().empty().

bool is_absolute() const;

10 Returns: true if pathstring contains an absolute path (27.10.4.1), else false.
11 [ Example: path("/").is_absolute() is true for POSIX-based operating systems, and false for Windows-based operating systems. —end example ]

bool is_relative() const;

12 Returns: !is_absolute().

# 27.10.8.4.11 path generation

path lexically_normal() const;

1 Returns: *this in normal form (27.10.4.12).

[ Example:
assert(path("foo//bar/..").lexically_normal() == "foo");
assert(path("foo///bar/../").lexically_normal() == "foo/");

The above assertions will succeed. The second example ends with a current directory (dot) element appended to support operating systems that use different syntax for directory names and regular file names.

On Windows, the returned path's directory-separator characters will be backslashes rather than slashes, but that does not affect path equality. —end example ]

path lexically_relative(const path& base) const;

2 Returns: *this made relative to base. Does not resolve (27.10.4.18) symlinks. Does not first normalize (27.10.4.12) *this or base.

3 Effects: Determines the first mismatched element of *this and base as if by:
auto [a, b] = mismatch(begin(), end(), base.begin(), base.end());

Then,

(3.1) — if a == begin() and b == base.begin(), returns path(); otherwise
(3.2) — if a == end() and b == base.end(), returns path("."); otherwise
(3.3) — returns an object of class path that is default-constructed, followed by
(3.3.1) — application of operator/("path("." )") for each element in [b, base.end()), and then
(3.3.2) — application of operator/= for each element in [a, end())).

[ Example:
assert(path("/a/d").lexically_relative("/a/b/c") == "../../d");
assert(path("/a/b/c").lexically_relative("/a/d") == "../b/c");
assert(path("/a/b/c").lexically_relative("a") == "b/c");
assert(path("/a/b/c").lexically_relative("/a/b/c/x/y") == "../..");
assert(path("/a/b/c").lexically_relative("a/b/c") == ".");
assert(path("/a/b").lexically_relative("c/d") == "");

The above assertions will succeed. On Windows, the returned path's directory-separator characters will