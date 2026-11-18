at a fixed core. This scheduling does not allow task migrations and must take into account load balance [8][9][10]and dynamic voltage frequency scaling (DVFS) technique[11][12].

# ## 3 Methodology

# ### 3.1 Basic Idea

Portable embedded systems have seen everywhere in recent years, such as smart phones. It can use in anywhere and anytime. User's demand is from desktop applications to portable products for electronic products. Such products usually require power by the battery, so battery power limitation becomes a problem. Therefore, power saving is an important thing.

Power consumption is the energy consumption per unit time. The power consumption can be divided into static power consumption and dynamic power consumption in CMOS circuits. Static power consumption is generated from leakage currents. Dynamic power consumption is caused to switch state when the charge and discharge power consumption. It is mainly caused by the processor for computation. Here, we only discuss dynamic power consumption. Dynamic power consumption is shown in Equation 2, \(\alpha\) is switching probability, it is the average number of conversions in logic gates. C is load capacitance, V is the processor's supply voltage and F is the processor's clock frequency. According to the Equation 2, four factors affect the dynamic power consumption. The value of \(\alpha\) and C is decided in the process and hardware circuit design. Therefore, adjusting voltage and frequency are two main ways to reduce dynamic power consumption in a system. The Equation 4 represents energy consumption. The T is time.

E = P\(_{dynamic}\) x T. (4)

As mentioned earlier in Equation 2, energy consumption is proportional to voltage, frequency and time. If we can make shorter execution time, we will reduce energy consumption. If we use a lower processor's voltage and frequency to execute, we will save more energy consumption.

# ### 3.2 System Architecture

We use tour own multicore system that composed of multiple 32-bit RISC processors, and each processor has its own L1 cache. Each RISC includes 8-pipeline stages. The instruction set has forty-eight instructions. Due to instruction specification is a special design that is different with common ARM and MIPS Instruction Set Architectures (ISA), we need to use a unique compiler for our multicore. The processors execute correctly after using the compiler compiles C code or assembly code.