# Jumps

Another instruction we need to know and understand before we look deeper into C and C++ functions is called JMP (Jump). Picture x64.9.6 shows instructions in memory and corresponding values of EIP register.

![](bbox=[0.112, 0.206, 0.888, 0.566])

Picture x64.9.6

We see that JMP instruction changes RIP to point to another memory address, and the program execution continues from that location. The code shown in Picture x64.9.6 loops indefinitely: this can be considered as a hang and CPU spike.