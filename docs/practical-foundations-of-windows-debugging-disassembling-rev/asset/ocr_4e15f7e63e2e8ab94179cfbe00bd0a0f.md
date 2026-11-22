# Chapter x86.1: Memory, Registers, and Simple Arithmetic

# Memory and Registers inside an Idealized Computer

Computer memory consists of a sequence of memory cells, and each cell has a unique address (location). Every cell contains a “number”. We refer to these “numbers” as contents at addresses (locations). Memory access is slower than arithmetic instructions and to improve this there are so-called registers to speed up complex operations that require memory to store temporary results. We can also think about them as standalone memory cells. The name of a register is its address.

| Address (Location) | Value | Register | Value |
| :--- | :--- | :--- | :--- |
| 100 | 0 | Register 1 | 0 |
| 101 | 0 | | |
| 102 | 1 | Register 2 | 10 |
| 104 | 1 | | |
| 105 | 2 | | |
| 106 | 0 | | |

Picture x86.1.1