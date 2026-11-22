I begin this chapter by describing the key features of QP-nano. I then walk you through the QP-nano version of the “Fly ‘n’ Shoot” game, which I introduced in Chapter 1, so that you can easily compare how QP-nano differs from the full-version QP. Next I describe the QP-nano source code. I conclude with some more QP-nano examples for a very small, ultra-low-power MSP430F2013 MCU [TI 07].

# 12.1 Key Features of QP-nano

QP-nano is a generic, portable, ultra-lightweight, event-driven infrastructure designed specifically for low-end 8- and 16-bit MCUs. As shown in Figure 12.1, QP-nano consists of a hierarchical event processor called QEP-nano, a minimal real-time framework called QF-nano, and a choice between a preemptive run-to-completion kernel called QK-nano or a cooperative “vanilla” kernel. The key QP-nano features are:

+   - Full support for hierarchical state nesting, including guaranteed entry/exit action execution on arbitrary state transition topology with up to four levels of state nesting
+   - Support for up to eight concurrently executing active objects¹ with deterministic, thread-safe event queues
+   - Support for events with a byte-wide signal (255 signals) and one scalar parameter, configurable to 0 (no parameter), 1, 2, or 4 bytes
+   - Direct event delivery mechanism with first-in, first-out (FIFO) queuing policy
+   - One single-shot time event (timer) per active object with configurable dynamic range of 0 (no time events), 1, 2, or 4 bytes
+   - Built-in cooperative “vanilla” kernel (see Section 6.3.7 in Chapter 6)
+   - Built-in preemptive RTC kernel called QK-nano (see Section 6.3.8 in Chapter 6)
+   - Low-power architecture with idle callback function for easy implementation of power-saving modes

¹ This does not mean that your application is limited to eight state machines. Each active object can manage any number of stateful components, as described in the “Orthogonal Component” state pattern in Chapter 5.