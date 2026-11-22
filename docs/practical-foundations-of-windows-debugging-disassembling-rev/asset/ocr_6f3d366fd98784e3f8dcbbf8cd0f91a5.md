# Jumps

Another instruction we need to know and understand before we look deeper into C and C++ functions is called JMP (Jump). Picture x86.9.6 shows instructions in memory and corresponding values of EIP register.

![](bbox=[0.156, 0.233, 0.843, 0.706])

Picture x86.9.6

We see that JMP instruction changes EIP to point to another memory address, and the program execution continues from that location. The code shown in Picture x86.9.6 loops indefinitely: this can be considered as a hang and CPU spike.