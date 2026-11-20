# Construction, Destruction, and Assignment

| Member Name | Description |
| :--- | :--- |
| constructor | constructs new `unique_ptr` |
| destructor | destroys managed object (if any) |
| operator= | assigns `unique_ptr` |

# Modifiers

| Member Name | Description |
| :--- | :--- |
| release | returns pointer to managed object and releases ownership |
| reset | replaces managed object |
| swap | swaps managed objects |

# Observers

| Member Name | Description |
| :--- | :--- |
| get | returns pointer to managed object |
| get_deleter | returns deleter used for destruction of managed object |
| operator bool | check if there is associated managed object |