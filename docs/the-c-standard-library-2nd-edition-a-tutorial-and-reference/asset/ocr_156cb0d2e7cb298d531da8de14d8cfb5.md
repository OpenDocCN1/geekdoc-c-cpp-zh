| | Array | Vector | Deque | List | Forward List | Associative Containers | Unordered Containers |
|---|---|---|---|---|---|---|---|
| Available since | TR1 | C++98 | C++98 | C++98 | C++11 | C++98 | TR1 |
| Typical internal data structure | Static array | Dynamic array | Array of arrays | Doubly linked list | Singly linked list | Binary tree | Hash table |
| Element type | Value | Value | Value | Value | Value | Set: value Map: key/value | Set: value Map: key/value |
| Duplicates allowed | Yes | Yes | Yes | Yes | Yes | Only multiset or multimap | Only multiset or multimap |
| Iterator category | Random access | Random access | Random access | Bidirectional | Forward | Bidirectional (element/key constant) | Forward (element/key constant) |
| Growing/shrinking | Never | At one end | At both ends | Everywhere | Everywhere | Everywhere | Everywhere |
| Random access available | Yes | Yes | Yes | No | No | No | Almost |
| Search/find elements | Slow | Slow | Slow | Very slow | Very slow | Fast | Very fast |
| Inserting/removing elements invalidates iterators | — | On reallocation | Always | Never | Never | Never | On rehashing |
| Inserting/removing references, pointers | — | On reallocation | Always | Never | Never | Never | Never |
| Allows memory reservation | — | Yes | No | — | — | — | Yes (buckets) |
| Frees memory for removed elements | — | Only with shrink_to_fit() | Sometimes | Always | Always | Always | Sometimes |
| Transaction safe (success or no effect) | No | Push/pop at the end | Push/pop at the beginning and end | All insertions and all erasures | All insertions and all erasures | Single-element insertions and all erasures if comparing doesn't throw | Single-element insertions and all erasures if hashing and comparing don't throw |

# Table 7.57. Overview of Container Abilities