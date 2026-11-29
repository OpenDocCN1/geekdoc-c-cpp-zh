# # PLUG AND PLAY AND POWER MANAGEMENT

The Windows Driver foundation (WDF) implements a fully integrated model for Plug and Play and power management. In this chapter, we will cover the Kernel Mode Driver Framework (KMDF) guidelines for implementing Plug and Play and power management. The model provides intelligent defaults so that some drivers do not require any code to support simple Plug and Play or power management.

# ## 7.1 Plug and Play and Power Management Overview

KMDF implements integrated Plug and Play and power management support as an internal state machine. An event is associated with the transition to each state, and a driver can supply callback routines that are invoked at each such state change.

If you are familiar with WDM drivers, you probably remember that any time the system power state changes, the WDM driver must determine the correct power state for its device and then issue power management requests to put the device in that state at the appropriate time. The KMDF state machine automatically handles the translation of system power events to device power events. For example, KMDF notifies the driver to

+   - Transition the device to low power when the system hibernates or goes to sleep.
+   - Enable the device’s wake signal so that it can be triggered while the system is running, if the device is idle.
+   - Enable the device’s wake signal so that it can be triggered while the system is in a sleep state.