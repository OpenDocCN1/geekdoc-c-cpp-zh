| N address |
| ARR address |
| return address |
| I |
| SUM |
| AVG |

The order of the components of the activation record depends on the implementation. We can now allocate this block of eight words statically.

Recall the question posed at the beginning of this chapter: how are the memory locations for variables determined? This system—static allocation of activation records, along with static allocation of any explicitly static variables—is the simplest and most efficient answer. Unfortunately, the chapter can’t end here, because this system suffers from a severe limitation. Since every activation of a given function uses the same block of memory for its activation-specific data, this system will fail if there is ever more than one activation of a function alive at the same time.

How would a program get more than one activation of the same function going at once? One way is for a function to be called recursively. When a function calls itself, the calling activation and the called activation are both alive at the same time. The two (or more) activations of the same function will overwrite each other’s variables if they share a single, static activation record. The early dialects of Fortran and Cobol got around this problem by making recursion illegal. This seemed like a sensible trade-off 50 years ago. Static allocation for activation records made programs slightly faster, and recursion didn’t seem that important. But today, almost all languages support recursion, including the modern dialects of Fortran and Cobol. Recursion necessitates a more sophisticated way of allocating activation records.