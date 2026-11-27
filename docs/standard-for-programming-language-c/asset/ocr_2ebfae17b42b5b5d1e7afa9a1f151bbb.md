Returns: s.type() == file_type::symlink.
bool is_symlink(const path& p);
bool is_symlink(const path& p, error_code& ec) noexcept;
Returns: is_symlink(symlink_status(p)) or is_symlink(symlink_status(p, ec)), respectively.
The signature with argument ec returns false if an error occurs.
Throws: As specified in 27.10.7.

# 27.10.15.25 Last write time

```
file_time_type last_write_time(const path& p);
file_time_type last_write_time(const path& p, error_code& ec) noexcept;
```

Returns: The time of last data modification of p, determined as if by the value of the POSIX stat structure member st_mtime obtained as if by POSIX stat (). The signature with argument ec returns file_time_type::min() if an error occurs.

Throws: As specified in 27.10.7.

```
void last_write_time(const path& p, file_time_type new_time);
void last_write_time(const path& p, file_time_type new_time,
error_code& ec) noexcept;
```

Effects: Sets the time of last data modification of the file resolved to by p to new_time, as if by POSIX futimens().

Throws: As specified in 27.10.7.

[Note: A postcondition of last_write_time(p) == new_time is not specified since it might not hold for file systems with coarse time granularity. — end note]

# 27.10.15.26 Permissions

```
void permissions(const path& p, perms prms);
void permissions(const path& p, perms prms, error_code& ec);
```

Requires: !((prms & perms::add_perms) != perms::none && (prms & perms::remove_perms) != perms::none).

Effects: Applies the effective permissions bits from prms to the file p resolves to, or if that file is a symbolic link and symlink_nofollow is not set in prms, the file that it points to, as if by POSIX fchmodat(). The effective permission bits are determined as specified in Table 127, where s is the result of (prms & perms::symlink_nofollow) != perms::none ? symlink_status(p) : status(p).

Table 127 — Effects of permission bits

| Bits present in prms | Effective bits applied |
|---|---|
| Neither add_perms nor remove_perms | prms & perms::mask |
| add_perms | s.permissions() | (prms & perms::mask) |
| remove_perms | s.permissions() & ~(prms & perms::mask) |

[Note: Conceptually permissions are viewed as bits, but the actual implementation may use some other mechanism. — end note]

Throws: As specified in 27.10.7.