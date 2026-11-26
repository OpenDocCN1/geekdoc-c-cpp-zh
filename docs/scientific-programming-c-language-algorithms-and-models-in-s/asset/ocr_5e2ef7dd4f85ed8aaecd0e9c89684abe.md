statements operating on data stored in a memory together with the program itself.

The CPU communicates with the exterior by means of devices for data input and output (I/O) or peripherals. Modern computers have rather many of these devices: the keyboard and the mouse, the screen and the printer, but also the loudspeakers, the microphone and the video camera. Also disks are I/O devices as their aim is to exchange data with the CPU.

Contrary to popular belief, CPUs can perform just few basic operations, which can be classified in three categories. More precisely, they can

+   (1) move data (from the memory to the CPU and vice versa, between two different memory locations, etc.).,
+   (2) compute simple operations (addition, subtraction, multiplication, division³, logical operations: AND, OR, NOT),
+   (3) control flow (we see below that CPUs execute operations sequentially; the control flow allows us to alter this sequence).

These operations are realized by miniature electronic circuits and are executed one after the other, timed by a device sending a periodic impulse, called clock³. The frequency of the clock is expressed in GHz. It is one of the most important features determining the process speed. At each impulse, the CPU executes an elementary operation. Thus, the higher the clock frequency, the more single operations are executed per second when the CPU is operative⁴.

The computer memory is an ordered series of elements (cells or locations) fit to store bit sequences. The ordinary memory is called the RAM (Random Access Memory: each element of the memory can be accessed in the same way and with the same speed). A memory element is made out of a group of bits of fixed length N. A number, called address is associated to each memory element. The address unambiguously identifies an element and indicates its position inside the sequence. A typical element

¹Some CPUs have functions allowing to move entire data blocks and communicating directly with the output peripherals, thus giving rise to graphic manipulation statements.

²Today, the CPU of any computer contains an FPU (Floating Point Unit) inside, which evaluates complex mathematical functions as the trigonometric ones, roots, logarithms, exponentials.

³For practical reasons, the clock generating circuit is often built inside the CPU chip, though logically speaking it is not part of it.

⁴The clock frequency is not the only feature determining the effective process speed though. Other important factors are the memory access speed, the performance of the I/O devices, the CPU capacity to execute elementary operations on certain data types (integers or rationals), etc.