the actual callback function used to notify the owner, and a `struct k_sem *sync_call`, a semaphore used internally for the synchronous `net_mgmt_event_wait()` function; and a union made up of a `uint32_t event_mask`, a mask of network events on which the handler should be called when those events occur, and `uint32_t raised_event`, an internal place holder for when a synchronous event wait is successfully unlocked on an event. `union net_mgmt_event_callback`. [anonymous] [anonymous] is a mask of network events on which the handler should be called when those events occur. This kind of mask can be modified as necessary to control whether a handler will be called or not.

A shell module instance can be connected to various transports for command input and output. Supported transport layers include Segger RTT, SMP, Telnet, UART, and USB.

# Zephyr Shell Module

As previously discussed, the shell module is a Unix-like shell that can be extended by adding user-defined command sets.

# Shell Commands

Shell commands are organized as a tree structure and are grouped into several categories. Root commands (level 0 commands) are collected together and organized in an alphabetically sorted manner in a dedicated memory section. Static subcommands (level > 0) are commands whose number and syntax are known at compile time and are created in software. Dynamic subcommands (level > 0) are created dynamically in software, and their number and syntax do not have to be known at compile time.