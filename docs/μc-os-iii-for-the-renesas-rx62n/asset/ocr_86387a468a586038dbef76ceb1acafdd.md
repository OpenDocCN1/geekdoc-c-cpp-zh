\EvalBoards\Renesas\YRDKRX62N\GNU RX\uCOS-III-Ex presents a project with a web server. This project combines µC/OS-III, µC/TCP-IP, µC/DHCPc, and µC/HTTPs to provide a web interface to the YRDKRX62N evaluation board’s temperature sensor and LEDs. This project is described in Chapter 8, “Web Server Example” on page 777.

\EvalBoards\Renesas\YRDKRX62N\GNU RX\uCOS-III-Lib is the directory where all the libraries can be found. This directory also contains the header files used to configure these libraries. These libraries are compiled for the RX62N to run the examples provided with this book, and possibly run examples created or modified by the reader. These libraries are:

+   uC-CPU.a is a linkable object file containing code for the µC/CPU module. µC/CPU contains CPU specific typedefeds, #defines, macros and functions. See Appendix B, “µC/CPU Port to the RX62N” on page 859 for additional details.

+   uC-DHCPC-V2.a is a linkable object file containing code for the µC/DHCPc module which is used by the TCP/IP stack to obtain the IP address from a router or, a Windows based PC using AutoIP or Link-Local address assignment.

+   uC-HTTPS.a is a linkable object file containing code for the µC/HTTPs module which is used by the Web Server example.

+   uC-LIB.a is a linkable object file containing code for the µC/LIB module which is used by the µC/TCP-IP stack.

+   uCOS-III.a is a linkable object file containing code for µC/OS-III.

+   uC-TCPIP-V2.a is a linkable object file containing code for the µC/TCP-IP stack which is used to run µC/Probe.