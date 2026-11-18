
| Name | Meaning |
| :--- | :--- |
| native_format | The native pathname format. |
| generic_format | The generic pathname format. |
| auto_format | The interpretation of the format of the character sequence is implementation-defined. The implementation may inspect the content of the character sequence to determine the format. [Note: For POSIX-based systems, native and generic formats are equivalent and the character sequence should always be interpreted in the same way. —end note] |

## 30.10.10.2 Enum class file_type [fs.enum.file_type]

1 This enum class specifies constants used to identify file types, with the meanings listed in Table 123.

| Constant | Meaning |
| :--- | :--- |
| none | The type of the file has not been determined or an error occurred while trying to determine the type. |
| not_found | Pseudo-type indicating the file was not found. [Note: The file not being found is not considered an error while determining the type of a file. —end note] |
| regular | Regular file |
| directory | Directory file |
| symlink | Symbolic link file |
| block | Block special file |
| character | Character special file |
| fifo | FIFO or pipe file |
| socket | Socket file |
| implementation-defined | Implementations that support file systems having file types in addition to the above file_type types shall supply implementation-defined file_type constants to separately identify each of those additional file types |
| unknown | The file exists but the type could not be determined |

## 30.10.10.3 Enum class copy_options [fs.enum.copy.opts]

1 The enum class type copy_options is a bitmask type (20.4.2.1.4) that specifies bitmask constants used to control the semantics of copy operations. The constants are specified in option groups with the meanings listed in Table 124. Constant none is shown in each option group for purposes of exposition; implementations shall provide only a single definition.

## 30.10.10.4 Enum class perms [fs.enum.perms]

1 The enum class type perms is a bitmask type (20.4.2.1.4) that specifies bitmask constants used to identify file permissions, with the meanings listed in Table 125.

## 30.10.10.5 Enum class perm_options [fs.enum.perm.opts]

1 The enum class type perm_options is a bitmask type (20.4.2.1.4) that specifies bitmask constants used to control the semantics of permissions operations, with the meanings listed in Table 126. The bitmask constants are bitmask elements. In Table 126 perm denotes a value of type perms passed to permissions.

### Table 124 — Enum class copy_options

| Option group controlling copy_file function effects for existing target files |
| :--- | :--- |
| Constant | Meaning |
| none | (Default) Error: file already exists. |
| skip_existing | Do not overwrite existing file, do not report an error. |
| overwrite_existing | Overwrite the existing file. |
| update_existing | Overwrite the existing file if it is older than the replacement file. |
| Option group controlling copy function effects for sub-directories |
| Constant | Meaning |
| none | (Default) Do not copy sub-directories. |
| recursive | Recursively copy sub-directories and their contents. |
| Option group controlling copy function effects for symbolic links |
| Constant | Meaning |
| none | (Default) Follow symbolic links. |
| copy_symlinks | Copy symbolic links as symbolic links rather than copying the files that they point to. |
| skip_symlinks | Ignore symbolic links. |
| Option group controlling copy function effects for choosing the form of copying |
| Constant | Meaning |
| none | (Default) Copy content. |
| directories_only | Copy directory structure only, do not copy non-directory files. |
| create_symlinks | Make symbolic links instead of copies of files. The source path shall be an absolute path unless the destination path is in the current directory. |
| create_hard_links | Make hard links instead of copies of files. |

## 30.10.10.6 Enum class directory_options [fs.enum.dir.opts]

The enum class type directory_options is a bitmask type (20.4.2.1.4) that specifies bitmask constants used to identify directory traversal options, with the meanings listed in Table 127.

## 30.10.11 Class file_status [fs.class.file_status]

```
namespace std::filesystem {
class file_status {
public:
// 30.10.11.1, constructors and destructor
file_status() noexcept : file_status(file_type::none) {}
explicit file_status(file_type ft,
perms prms = perms::unknown) noexcept;
file_status(const file_status&) noexcept = default;
file_status(file_status&&) noexcept = default;
~file_status();
// assignments:
file_status& operator=(const file_status&) noexcept = default;
file_status& operator=(file_status&&) noexcept = default;
```

### Table 125 — Enum class perms

| Name | Value (octal) | POSIX macro | Definition or notes |
| :--- | :--- | :--- | :--- |
| none | 0 | | There are no permissions set for the file. |
| owner_read | 0400 | S_IRUSR | Read permission, owner |
| owner_write | 0200 | S_IWUSR | Write permission, owner |
| owner_exec | 0100 | S_IXUSR | Execute/search permission, owner |
| owner_all | 0700 | S_IRWXU | Read, write, execute/search by owner; owner_read | owner_write | owner_exec |
| group_read | 040 | S_IRGRP | Read permission, group |
| group_write | 020 | S_IWGRP | Write permission, group |
| group_exec | 010 | S_IXGRP | Execute/search permission, group |
| group_all | 070 | S_IRWXG | Read, write, execute/search by group; group_read | group_write | group_exec |
| others_read | 04 | S_IROTH | Read permission, others |
| others_write | 02 | S_IWOTH | Write permission, others |
| others_exec | 01 | S_IXOTH | Execute/search permission, others |
| others_all | 07 | S_IRWXO | Read, write, execute/search by others; others_read | others_write | others_exec |
| all | 0777 | | owner_all | group_all | others_all |
| set_uid | 04000 | S_ISUID | Set-user-ID on execution |
| set_gid | 02000 | S_ISGID | Set-group-ID on execution |
| sticky_bit | 01000 | S_ISVTX | Operating system dependent. |
| mask | 07777 | all | set_uid | set_gid | sticky_bit |
| unknown | 0xFFFF | | The permissions are not known, such as when a file_status object is created without specifying the permissions |

### Table 126 — Enum class perm_options

| Name | Meaning |
| :--- | :--- |
| replace | permissions shall replace the file's permission bits with perm |
| add | permissions shall replace the file's permission bits with the bitwise OR of perm and the file's current permission bits. |
| remove | permissions shall replace the file's permission bits with the bitwise AND of the complement of perm and the file's current permission bits. |
| nofollow | permissions shall change the permissions of a symbolic link itself rather than the permissions of the file the link resolves to. |

### Table 127 — Enum class directory_options

| Name | Meaning |
| :--- | :--- |
| none | (Default) Skip directory symlinks, permission denied is an error. |
| follow_directory_symlink | Follow rather than skip directory symlinks. |
| skip_permission_denied | Skip directories that would otherwise result in permission denied. |

```
```
// 30.10.11.3, modifiers
void type(file_type ft) noexcept;
void permissions(perms prms) noexcept;
```

```
// 30.10.11.2, observers
file_type type() const noexcept;
perms permissions() const noexcept;
};
```

1 An object of type file_status stores information about the type and permissions of a file.

## 30.10.11.1 file_status constructors [fs.file_status.cons]

```
explicit file_status(file_type ft, perms prms = perms::unknown) noexcept;
```

1 Postconditions: type() == ft and permissions() == prms.

## 30.10.11.2 file_status observers [fs.file_status.obs]

```
file_type type() const noexcept;
```

1 Returns: The value of type() specified by the postconditions of the most recent call to a constructor, operator=, or type(file_type) function.

```
perms permissions() const noexcept;
```

2 Returns: The value of permissions() specified by the postconditions of the most recent call to a constructor, operator=, or permissions(perms) function.

## 30.10.11.3 file_status modifiers [fs.file_status.mods]

```
void type(file_type ft) noexcept;
```

1 Postconditions: type() == ft.

```
void permissions(perms prms) noexcept;
```

2 Postconditions: permissions() == prms.

## 30.10.12 Class directory_entry [fs.class.directory_entry]

```
namespace std::filesystem {
class directory_entry {
public:
// 30.10.12.1, constructors and destructor
directory_entry() noexcept = default;
directory_entry(const directory_entry&) noexcept = default;
directory_entry(directory_entry&&) noexcept = default;
explicit directory_entry(const path& p);
directory_entry(const path& p, error_code& ec);
~directory_entry();
// assignments:
directory_entry& operator=(const directory_entry&) = default;
directory_entry& operator=(directory_entry&&) noexcept = default;
// 30.10.12.2, modifiers
void assign(const path& p);
void assign(const path& p, error_code& ec);
void replace_filename(const path& p);
```
