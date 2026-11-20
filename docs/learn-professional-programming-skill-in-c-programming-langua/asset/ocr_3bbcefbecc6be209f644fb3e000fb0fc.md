programming technique is used that is called Terminates and Stay Resident (TSR) Programming. The Terminates and Stay Resident programming is used to make the changes permanent in the Interrupt Vector Table. The TSR programming will be covered in details later in this chapter.

# Accessing an Interrupt from IVT through its Memory Address

Each interrupt in the Interrupt Vector Table (IVT) has its own memory address. The memory address of an interrupt is a far address. A single far address is 4 bytes address and it has two parts. Each part of a far address occupies 2 bytes space. The first 2 bytes are called segment address and the last 2 bytes are called offset address. The segment part of the interrupt address is always 0 and the offset part of the interrupt address can be determined by the following formula:

| Offset address of an interrupt = interrupt number * 4 |

To calculate the far address of an interrupt we first take the interrupt number in decimal form then we multiply it by 4 and after multiplication we convert the calculated address into hexadecimal form. For example, the far address of the interrupt # 9 is 0000:0024 because 9 * 4 = 36 which is in decimal form. When we convert 36 into hexadecimal form then it becomes 24. The first 4 bits 0000 indicates the segment address and the last four bits 0024 indicate the offset address similarly, the far address of the interrupt # 65h is 0000:0194 in hexadecimal form. In this case the first four bits 0000 indicates the segment address and the last four bits 0194 indicates the offset address.

# Terminate and Stay Resident (TSR) Programming

It is a programming technique that makes a program memory resident or keeps a program remains in the memory after its termination. When we make a program memory resident using the TSR programming technique then that program terminates but it remains in the memory and work in the background. A memory