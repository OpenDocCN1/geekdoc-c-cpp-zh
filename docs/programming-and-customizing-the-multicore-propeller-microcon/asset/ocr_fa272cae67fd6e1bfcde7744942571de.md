PST Debug LITE allows you to add breakpoints and commands that display I/O pin states and their directions, as well as lists of variables and their values, with a few simple commands sprinkled into your code. This is one example in a set of free resources available for debugging; others are available through the Propeller Chip forum's *Getting Started and Key Thread Index* at http://forums.parallax.com.

# VIEWPORT

For more elusive bugs, as well as for folks who are accustomed to IDE-style PC programming environments, Hanno Sander's *ViewPort* software provides a powerful set of tools for developing Propeller applications. ViewPort's Spin language Debugger offers familiar features like runtime stepping, breakpoints, and flyover variable display and update options, shown in Fig. 3-15a.

# VIEWPORT—WHERE TO GET IT

The latest version of ViewPort is available for a 30-day free trial from www.parallax.com. Just type “ViewPort” in the Search field and click Go. ViewPort was developed by Hanno Sander, and extensive application information and tutorials are available from Hanno's www.mydancebot.com web site.

ViewPort also takes advantage of the Propeller chip's multicore design to provide a more advanced set of instrumentation and diagnostic tools with no extra hardware required. These tools are listed in Table 3-1 and shown in Fig. 3-15b, and they make it possible to analyze Propeller chip programs and application circuits with instruments that transform your Propeller chip into its own electronic workbench.

# PASD—THE PROPELLER ASSEMBLY LANGUAGE DEBUGGER

Propeller Assembly Language can be especially useful for applications that require higher-speed processing, precise timing, or both. There are already many published objects with assembly code and Spin language interfaces for common tasks like communication, sensor monitoring, motor control, a variety of math algorithms, video display, and more. The *Propeller Assembly Source Code Debugger (PASD)* software shown in Fig. 3-16 is a free yet invaluable tool for anyone who needs to modify existing assembly code or write a Spin + assembly language object from scratch.

Later in this chapter we will see a brief PASD example that demonstrates setting breakpoints, stepping through assembly code, checking variable values in the Propeller chip's processor (cog) and shared (Main) memory areas, and viewing I/O pin states.