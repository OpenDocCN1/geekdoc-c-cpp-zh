# 27.10.8.4.8 path compare [path.compare]

```
int compare(const path& p) const noexcept;
```

+   Returns:
+   — A value less than 0, if native() for the elements of *this are lexicographically less than native() for the elements of p; otherwise,
+   — a value greater than 0, if native() for the elements of *this are lexicographically greater than native() for the elements of p; otherwise,
+   — 0.

Remarks: The elements are determined as if by iteration over the half-open range [begin(), end()) for *this and p.

```
int compare(const string_type& s) const noexcept;
int compare(const basic_string_view<value_type> s) const;
3 Returns: compare(path(s)).
int compare(const value_type* s) const
4 Returns: compare(path(s)).
```

# 27.10.8.4.9 path decomposition [path.decompose]

```
path root_name() const;
```

+   1 Returns: root-name, if pathstring includes root-name, otherwise path().

```
path root_directory() const;
```

+   2 Returns: root-directory, if pathstring includes root-directory, otherwise path().

```
path root_path() const;
```

+   3 Returns: root_name() / root_directory().

```
path relative_path() const;
```

+   4 Returns: A path composed from pathstring, if !empty(), beginning with the first filename after root-path. Otherwise, path().

```
path parent_path() const;
```

+   5 Returns: (empty()) || begin() == --end()) ? path() : pp, where pp is constructed as if by starting with an empty path and successively applying operator/= for each element in the range [begin(), --end()).

```
path filename() const;
```

+   6 Returns: empty() ? path() : *--end().

```
[ Example:
std::cout << path("/foo/bar.txt").filename(); // outputs "bar.txt"
std::cout << path("/").filename(); // outputs "/"
std::cout << path(".").filename(); // outputs "."
std::cout << path("..").filename(); // outputs ".."
— end example]
```

```
path stem() const;
```