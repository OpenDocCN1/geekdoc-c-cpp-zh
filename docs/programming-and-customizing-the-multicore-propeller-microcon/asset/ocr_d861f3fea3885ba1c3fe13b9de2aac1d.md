keyboard calls, and so forth. Alas, if you were to develop a system from the ground up and design drivers for NTSC, VGA, keyboard, and so on, you would be wise to design all the APIs in a similar fashion, with conventions for function calls, inputs, and outputs so that technologies like RPC calls and others could be implemented more easily.

> # WHAT IS COM?
> 
> Microsoft's COM technology, which stands for *component object model*, is actually an example of normalization of data and methods. The idea here is that COM defines a binary pattern for data structures and interfacing the methods; thus, any language that follows the specification can use COM objects. Moreover, COM objects can be used remotely, just like RPC calls in a way, using a technology called D-COM or *distributed COM*. So the idea of interface and data structure normalization is a good one.

# Client/Host Console Development

The CCP is the ringleader of the whole project; it ties together the user input (RCP commands), drivers, and initialization and monitoring into a single process running on a single core. In this section, we are going to discuss the program in brief and take a look at some of the code. Referring to Fig. 10-11, the CCP is a Spin program that begins with the usual Propeller declarations to initialize the Propeller chip for the target hardware. In this case, that's a Propeller Demo Board. The init code is shown here:

```
CON
_clkmode = xtall + pll16x   ' Enable ext clock and pll times 16
_xinfreq = 5_000_000        ' Set frequency to 5 MHz
_stack = 128                ' Accommodate stack
```

Next, there are some constants to make parsing easier that define a number of ASCII symbols; here's an excerpt:

```
CLOCKS_PER_MICROSECOND = 10   ' Used for delay function

' ASCII codes for ease of parser development
ASCII_A   = 65
ASCII_B   = 66
ASCII_C   = 67
ASCII_D   = 68
ASCII_E   = 69
ASCII_F   = 70
ASCII_G   = 71
ASCII_H   = 72
ASCII_I   = 73
ASCII_O   = 79
```