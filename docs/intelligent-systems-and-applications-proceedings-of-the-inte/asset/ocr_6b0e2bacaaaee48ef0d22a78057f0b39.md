# 3 System Design and Implementation

# 3.1 System Architecture

My computers were native and virtual machines. The hypervisor used Xen, and Virtual Machine Manager (VMM) graphical user interface to manage VMs and support the Xen commands. With the XEN hotplug PCI passthrough, VM can use GPU.

# 3.2 Graphics Processing Unit

Tesla C2050/C2070/C2075 Computing Processor Board The Tesla C2050, Tesla C2070, and Tesla C2075 GPUs are based on the next-generation CUDA architecture codenamed Fermi. The 20-series family of Tesla GPUs support many must have features for technical and enterprise computing including c++ support, Ecc memory for uncompromised accuracy and scalability, and a 7X increase in double precision performance compared Tesla 10-series GPUs. Compared to the latest quad-core CPUs, Tesla C2050, Tesla C2070, and Tesla C2075 computing Processors deliver equivalent supercomputing performance at tenth the cost and twentieth the power consumption. Compared to the Tesla C2050 and Tesla C2070, Tesla C2075 consumes less power. The specifications of Tesla C2050, C2070, and C2075 are shown below.

+   – Fermi GF100
+   – CUDA Compute capability 2.0
+   – 448 CUDA cores (14 × 32)
+   – 1.15 GHz core frequency
+   – 1.03 Tflops Single Precision
+   – 515 Gflops Double Precision
+   – Tesla C2050: 3GB GDDR5 memory
+   – Tesla C2070: 6GB GDDR5 memory
+   – Tesla C2075: 6GB GDDR5 memory
+   – 144 GB/s memory bandwidth
+   – 1.5 GHz memory frequency
+   – Tesla C2050: 235W TDP power consumption
+   – Tesla C2070: 247W TDP power consumption
+   – Tesla C2075: 225W TDP power consumption

# 4 Experimental Results

# 4.1 Experimental Environment

Experiments are conducted in the experimental environment with the four machines described in the last chapter. The nodes hardware specification is listed in the following table. The following table lists the hardware/software specifications of virtual machines. I created four virtual machines with the same specification but in different CPU models and different GPUs. Each VM is in a different physical machine.