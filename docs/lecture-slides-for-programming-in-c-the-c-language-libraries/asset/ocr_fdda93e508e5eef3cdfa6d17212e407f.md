# Basic

| Member Name | Description |
| :--- | :--- |
| constructor | constructs object |
| operator= | atomically store value into atomic object |
| is_lock_free | check if atomic object is lock free |
| store | atomically replaces value of atomic object with given value |
| load | atomically reads value of atomic object |
| operator T | obtain result of load |
| exchange | atomically replaces value of atomic object with given value and obtain value of previous value |
| compare_exchange_weak | similar to exchange_strong but may fail spuriously |
| compare_exchange_strong | atomically compare value of atomic object to given value and perform exchange if equal or load otherwise |