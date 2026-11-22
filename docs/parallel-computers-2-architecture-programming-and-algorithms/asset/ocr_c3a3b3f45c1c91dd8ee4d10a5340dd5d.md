operations, performing floating-point arithmetic at a maximum rate of 1.5 Mflop/s. One of the major tasks of the scalar processor is to pre-process vector instructions. This includes optimisations, checking for vector hazards and the insertion of various data fields into the vector instruction format. These operations were performed using sixteen 120-bit vector data buffers, which each held a vector instruction descriptor. Completed instructions were passed onto the array control unit, which queued instructions, finally decoding and broadcasting microcode control to the array section of the BSP. It should be noted that the control processor was completely overlapped with the array section of the BSP. When initialised, the queue of instructions in the array control unit would keep the array section processing continuously. The scalar processor independently processed scalar instructions and pre-processed vector instructions. This approach was pioneered in the ILLIAC IV design, where careful assembler coding was required to exploit the overlap. In the BSP the scalar processor and array control unit hardware provided the necessary run-time operations.

The array section of the BSP contained four units which taken cyclically form a five-element pipeline. The operations or tasks performed by this pipeline are as follows:

+   (a) read parallel memory for operands;
+   (b) align operand data with arithmetic units;
+   (c) perform operation;
+   (d) align result data with memory banks;
+   (e) store results in parallel memory.

These operations are overlapped with successive sets of 16 elements taken from the vector instructions processed by the array control unit. The number of clock periods (160 ns) required for each of these tasks is variable, depending on the number of operands and operations performed. The overlap of this pipeline is controlled using different microcode fragments called templates, which describe the amount of overlap in these tasks.

The arithmetic units were general-purpose and driven by a single broadcast micro-instruction sequence. The control word is over 100 bits wide and provides direct access to the primitive functions of the AUS, which in addition to floating-point operators have a comprehensive set of field manipulation and editing operators. These include special FORTRAN format conversion operators.

Floating-point addition and multiplication both required two clock periods of 160 ns, giving a maximum processing rate for one au of 3 Mflop/s. The array of 16 thus gives the peak rate of 50 Mflop/s noted earlier. Floating-point division and square rooting are both implemented using a Newton - Raphson