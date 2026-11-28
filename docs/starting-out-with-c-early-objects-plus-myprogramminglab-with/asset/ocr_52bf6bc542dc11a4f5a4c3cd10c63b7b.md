# # CHAPTER 10 Pointers

| Section | Title |
|---|---|
| 10.1 | Pointers and the Address Operator |
| 10.2 | Pointer Variables |
| 10.3 | The Relationship Between Arrays and Pointers |
| 10.4 | Pointer Arithmetic |
| 10.5 | Initializing Pointers |
| 10.6 | Comparing Pointers |
| 10.7 | Pointers as Function Parameters |
| 10.8 | Pointers to Constants and Constant Pointers |
| 10.9 | Focus on Software Engineering: Dynamic Memory Allocation |
| 10.10 | Focus on Software Engineering: Returning Pointers from Functions |
| 10.11 | Returning Pointers to Class Objects and Structures |
| 10.12 | Focus on Software Engineering: Selecting Members of Objects |
| 10.13 | United Cause Relief Agency Case Study |
| 10.14 | Tying It All Together: Pardon Me, Do You Have the Time? |

# ## 10.1 Pointers and the Address Operator

> > CONCEPT: Every variable is assigned a memory location whose address can be retrieved using the address operator &. The address of a memory location is called a pointer.

Every variable in an executing program is allocated a section of memory large enough to hold a value of that variable's type. Current C++ compilers that run on PCs usually allocate a single byte to variables of type char, two bytes to variables of type short, four bytes to variables of type float and long, and 8 bytes to variables of type double.