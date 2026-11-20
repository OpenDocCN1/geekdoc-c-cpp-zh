# Observers

| Member Name | Description |
| --- | --- |
| `use_count` | returns number of `shared_ptr` objects referring to same managed object |
| `expired` | checks if referenced object was already deleted |
| `lock` | creates `shared_ptr` that manages referenced object |
| `owner_before` | provide owner-based ordering of weak pointers |