| Bank 15 | 0x00FF | SFR - Free | 0xFFF |
|---|---|---|---|
| | | | 0x7FF |
| | | | 0xFFF |
| Bank 14 to Bank 3 | | | |
| Bank 2 | 0x00FF | Free | 0x2FF |
| Bank 1 | 0x00FF | GPR | 0x1FF |
| Bank 0 | 0x00FF | GPR | 0x0FF |
| | 0x000 | Access RAM | 0x0FF |
| | | | 0x07F |
| | | | 0x000 |

Figure 559.1: Data storage organization for the PIC18CXX2 devices[946]. The 4096 bytes of storage can be treated as a linear array or as 16 banks of 256 bytes (different instructions and performance penalties are involved). Some storage locations hold Special Function Registers (SFR) or General Purpose Registers (GPR). Free denotes storage that does not have a presassigned usage and is available for general program use.

```
int f(void)
{
if (glob_p == NULL)
return 1;
glob_p = (struct tag *)malloc(8);
return 0;
}
```

a translator knows nothing about the pointed-to type (apart from its tag name, and it would be an unusual implementation that based alignment decisions purely on this information). If pointers to different structure types had different representations and alignments, the implementation would have to delay generating machine code for the function f until link-time.

# C90

This requirement was not explicitly specified in the C90 Standard.

# C++

The C++ Standard follows the C90 Standard in not explicitly stating any such requirement.

# Other Languages

Most languages do not get involved in specifying details of pointer representation and alignment.

# Coding Guidelines

The fact that the two kinds of pointers have the same representation requirements does not mean that they represent a reference to the same object with the same pattern of bits (any more than two pointers of the same type are required to). The guideline recommendation dealing with the use of representation information is applicable here.

All pointers to union types shall have the same representation and alignment requirements as each other.

# Commentary

The chain of deductions made for pointers to structure types also apply to pointer-to union types.