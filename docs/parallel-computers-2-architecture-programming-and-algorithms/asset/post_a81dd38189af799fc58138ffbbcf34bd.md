
then any decision concerning the partitioning of control between host and array controller is in effect a decision about whether constructions of basic array processes may be determined by the array controller, or whether they must be determined by the transputer host.

If sequences of these basic array processes are to be determined by the array controller, allowing complete programs (processes) to run on the array, then for concurrent operation of the host and array, there must be communication between host and array to provide the necessary synchronisation events. This concurrent operation between host and array is illustrated in OCCAM in the example below.

```
PAR
  SEQ -- HOST PROCESS
    ARRAY ! SOMETHING
    HOST.PROCESS.1
    ARRAY ? SOMETHING.ELSE
    HOST.PROCESS.2
  SEQ -- ARRAY PROCESS
    ARRAY ? SOMETHING
    ARRAY.PROCESS.1
    ARRAY ! SOMETHING.ELSE
    ARRAY.PROCESS.2
```

In this example the host initiates action in the array and proceeds. At some later stage the two processes synchronise by a communication initiated from the array and both then proceed, perhaps modifying their actions based on that communication. In this control model synchronising communications may be initiated by host or array.

If we wish to overlap processing and communication, so that efficiency is not lost in achieving synchronisation, then this model must be modified to allow both host and array to run their respective processes in parallel. This is illustrated in the example below, where the synchronising communications have been hidden within host and array processes.

```
PAR
  PAR -- HOST PROCESS
    HOST.PROCESS.1
    HOST.PROCESS.2
  PAR -- ARRAY PROCESS
    ARRAY.PROCESS.1
    ARRAY.PROCESS.2
```

To implement this model requires an array sequencer that can support multiple, concurrent processes. It would need to be interruptible, so that an array process requiring communication with the host could be suspended, while communications were proceeding, and resumed on completion of the communication. However, the overheads in this process switching are large, and the microcontroller required is complex. Thus in the RPA we have opted for the alternative of indivisible array orders.

This approach excludes synchronisation between processes running on the host and array, except on initiation and termination of the array process. It has a number of advantages. Because there is no need for synchronisation within an array process, there is now no need for array orders to be suspended. Entry micro-routines can run to completion using a simpler microsequencer. Some mechanism for supporting concurrent process execution on the array is desirable, however, as there may be communication before and after each micro-routine, and it is still desirable to overlap this with processing. Such parallelism may, however, be implemented using a single process queue, containing active processes; an interruptible sequencer would require at least

![](img/e827a1dffa5276576313dc41ef4c7c70_359_0.png)

FIGURE 3.61 The structure of the RPA control unit.

two process queues, for active and suspended processes, with support for suspending and activating processes to achieve synchronisation.

Figure 3.61 gives a more detailed view of the transputer control system, which contains a single multiprocess process queue, through which the transputer and microcontroller communicate. Within this implementation, array microcode routines provide processes which can be considered as indivisible extensions to the host's instruction set, and which map into the OCCAM language. PAR and SEQ constructors, and array and host processes, may now be freely mixed, with communication (hidden in the example below) providing synchronising events and control flow where required:

```
-- HOST/ARRAY PROCESS
SEQ
.
.
.
PAR
  HOST.PROCESS.1
  SEQ
    ARRAY.PROCESS.1
    ARRAY ? SOMETHING
    PAR
      HOST.PROCESS.2
      IF
        SOMETHING = GOOD
        ARRAY.PROCESS.2
        TRUE
        ARRAY.PROCESS.3
```

Using this system, a sequence of array processes which require no synchronising communications may be buffered in the array controller with control passing from one to the next without recourse to host interaction. They are added to the process queue in the array controller and then executed from this queue in sequence. Likewise, parallel array processes may also be queued for execution on the array.

A considerable volume of low-level software has been implemented in the design of the RPA computer system, using the RPA simulator-based microcode development system (Jesshope and Stewart 1986). This provides a simulator of a 32 x 32 array and controller, implemented on the binary image of the microcode. It uses the graphics hardware of an ICL Perq workstation to implement this. The system provides programming by menu and is illustrated in figure 3.62. It can provide interactive data and

| 4-bit | Microcode | Not used | Quit |
|---|---|---|---|
| Main Selection | Make your selection. | | Edit Insert Others |
| Simulate | Configure | Display | Keys | I/O | Set Date | Data Window |

| CONTINUING | LA 0 | ... |
| JMP LINK | LA 1 0 | ... |
| CONTINUE | LA 1 0 | ... |
| CONTINUE | ... | ... |
| JMP LINK | ... | ... |
| JSR LINK | ... | ... |
| CONTINUE | ... | ... |
| STEP | ... | ... |
| FOR CYC | ... | ... |
| NEXT | ... | ... |
| HALT | ... | ... |
| LOAD | ... | ... |
| FOR BLM | ... | ... |
| RETURN | ... | ... |
| RETURN | ... | ... |
| FOR BLM | ... | ... |
| LEAVE | ... | ... |
| RETURN | ... | ... |

![](img/e827a1dffa5276576313dc41ef4c7c70_361_0.png)

FIGURE 3.62 The RPA microcode development system, showing menu-driven graphical input of microcode.

configuration editing, microcode editing and full array and controller simulation with graphical display of all internal states and buses, if required for debugging.

The RPA as a transputer-based workstation with a 32 x 32 array will provide between 20 and 100 Mflop/s on 32-bit floating-point numbers, assuming a clock rate of 10 MHz. Because of the serial nature of arithmetic implemented on the array, maximum performance will be dependent on the precision of the data. For example, 32-bit integer addition of 32 x 32 arrays will be performed at a rate of approximately 200 Mop/s, whereas 8-bit integer addition will be performed at almost four times this rate, which is almost a thousand million operations per second (1 Gop/s). Indeed, boolean operations can be performed at a rate of 20 Gop/s and it is possible to associate on character data at the rate of about 1 Gop/s.

Table 3.11 gives examples of performance estimates provided by running real code on the simulator. The only assumption contained within these figures is a clock period of 100 ns, which is justified by electrical simulation of the test chip.

## (iv) Data structure mapping

The RPA array can be viewed as a very flexible array of processing units where, as the array size increases, the number of bits in the processing unit decreases. Figure 3.57 illustrates this concept. It should be noted that rectangular, as well as square, arrays may be directly configured. It is also possible to map multidimensional arrays over the RPA structure, and providing the array bounds are powers of two, any remappings to activated data may be efficiently coded. Figure 3.63 illustrates the shifts required to provide communication within 8-bit processing units. Use is made of the reconfiguration bits to provide boundaries for single shift operations and long-range shifts. The direction registers provide the ability to perform

TABLE 3.11 Performance estimates for the RPA computer system over 1024 operations. (All figures in millions of operations per second.) All floating-point operations are full IEEE specification, with denormalisation and rounding. IBM format floating-point is very much faster.

| Operation | Performance |
|---|---|
| 8-bit integer addition | 930 |
| 16-bit integer addition | 465 |
| 32-bit integer addition | 233 |
| 8-bit integer multiplication | 128 |
| 32-bit integer multiplication | 16 |
| 32-bit integer multiplication | 5 |
| 32-bit floating-point addition | 18 |
| 32-bit floating-point multiplication | 6 |
| 32-bit floating-point division | 6 |
| 32-bit maximum | 790 |
| string matching | 500–1000 |
