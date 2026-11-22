![](bbox=[0.22, 0.1, 0.78, 0.6])

This family of instructions takes 1.5 cycles to execute and during this time reads an operand and writes the sum bit back to the same location (most instructions take only one cycle to execute, see below), thus saving half a cycle over an accumulator addition followed by a store accumulator instruction.

Parity processing elements (not illustrated in the figures) are incorporated into the design. These check both memory and logical functions (Hunt 1978). Also when acting as 2900 memory, a full Hamming error code is maintained, which gives single error correction and double error detection on every 64 bits of data read.

Instructions in the DAP are executed in two phases, the fetch and execute cycles. Each of these cycles is 200 ns in the main-frame DAP. However when an instruction appears after and within the scope of a special hardware DO loop instruction, then the first phase which fetches the instruction will only