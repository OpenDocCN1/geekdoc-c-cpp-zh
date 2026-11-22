# 2.3.15 Stand-alone Interrupt Service Routines

In the PaulOS_F020 RTOS, a simple method of having one or more stand-alone interrupt service routines (ISRs) which would run whenever some interrupt is generated has been included. All we have to do is to set to '1' the corresponding interrupt in the PaulOS_F020_Parameters.H file. For example if we intend to have an ISR running under the EXT 0 (i.e. INT0) interrupt (and not under RTOS control as a task with an OS_WAITI(0) command), then we have to make sure to set to '1' the corresponding #define statements in PaulOS_F020_Parameters.H file.

```
#define STAND_ALONE_ISR_00 1 // EXT0 - set to 1 if using this interrupt as a stand alone ISR
```

Then as shown in Figure 2-3 to the INT0 ISR itself also includes the commands OS_PAUSE_RTOS() when starting the ISR and then OS_RESUME_RTOS() at the end in order to resume the RTOS before exiting the ISR. This would ensure that the RTOS does not interfere with the stand-alone ISR. It is also best to use register banks 2 or 3 for these ISRs.

```
void ISR_EXT0(void) interrupt 0 using 2 // using register bank 2
{
    OS_PAUSE_RTOS()        // Disable the RTOS, used in a stand-alone ISR
    /* Our service routine code goes here */
    /* Our service routine code goes here */
    /* Our service routine code goes here */
    OS_RESUME_RTOS()       // Re-enable the RTOS, before exiting the stand-alone ISR
}
```

Figure 2-3 Example of a stand-alone ISR, interrupting the RTOS and executing immediately when the interrupt occurs

# 2.4 PaulOS_F020_Parameters.h header file

This is the RTOS parameters header file. We would mainly just need to set the TICK_TIMER, TICKTIME and NOOFTASKS parameters to reflect out particular application program. If we intend to use some stand-alone ISR, then that particular interrupt has to be selected (set to '1') in this header file as explained earlier on in section 2.3.15.

Note that the C8051F020.h used in these programs is a modified version of the standard C8051F02x header file. A complete listing is given in (A.5 C8051F020.H) which includes extra sfr16 declarations and name definitions of individual bits of all the SFRs, even those that are not bit addressable. With these extra definitions, these 'non-addressable' bits can be set or cleared using bit-wise OR and bit-wise AND. Using the standard header file, certain instructions would not work since the named bit or SFR would not have been pre-defined.