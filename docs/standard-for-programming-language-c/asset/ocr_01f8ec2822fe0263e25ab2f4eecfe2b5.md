# ## 27.10.15.3 Copy [fs.op.copy]

```
```cpp
void copy(const path& from, const path& to);
void copy(const path& from, const path& to, error_code& ec) noexcept;
```
```

+   1 Effects: Equivalent to copy(from, to, copy_options::none) or copy(from, to, copy_options::none, ec), respectively.

```
```cpp
void copy(const path& from, const path& to, copy_options options);
void copy(const path& from, const path& to, copy_options options,
 error_code& ec) noexcept;
```
```

+   2 Requires: At most one constant from each option group (27.10.10.2) is present in options.

+   3 Effects: Before the first use of f and t:

+   (3.1) — If
+   (options & copy_options::create_symlinks) != copy_options::none ||
+   (options & copy_options::skip_symlinks) != copy_options::none
+   then auto f = symlink_status(from) and if needed auto t = symlink_status(to).

+   (3.2) — Otherwise, if
+   (options & copy_options::copy_symlinks) != copy_options::none
+   then auto f = symlink_status(from) and if needed auto t = status(to).

+   (3.3) — Otherwise, auto f = status(from) and if needed auto t = status(to).

Effects are then as follows:

+   (3.4) — An error is reported as specified in 27.10.7 if:

+   (3.4.1) — !exists(f), or

+   (3.4.2) — equivalent(from, to), or

+   (3.4.3) — is_other(f) || is_other(t), or

+   (3.4.4) — is_directory(f) && is_regular_file(t).

+   (3.5) — Otherwise, if is_symlink(f), then

+   (3.5.1) — If (options & copy_options::skip_symlinks) != copy_options::none then return.

+   (3.5.2) — Otherwise if
+   !exists(t) && (options & copy_options::copy_symlinks) != copy_options::none
+   then copy_symlink(from, to).

+   (3.5.3) — Otherwise report an error as specified in 27.10.7.

+   (3.6) — Otherwise, if is_regular_file(f), then

+   (3.6.1) — If (options & copy_options::directories_only) != copy_options::none, then return.

+   (3.6.2) — Otherwise if (options & copy_options::create_symlinks) != copy_options::none, then
+   create a symbolic link to the source file.

+   (3.6.3) — Otherwise if (options & copy_options::create_hard_links) != copy_options::none,
+   then create a hard link to the source file.

+   (3.6.4) — Otherwise if is_directory(t), then copy_file(from, to/from.filename(), options).

+   (3.6.5) — Otherwise, copy_file(from, to, options).

+   (3.7) — Otherwise, if