L15.4(3) We are using a µC/OS-II memory partition for the storage of all the FPU contexts. OSFPPartPtr is a pointer to the partition created for this purpose. Because OSFPPartPtr is declared static, your application does not know it exists.

L15.4(4) OSFPPart[][] is the actual partition that holds the storage for all of the FPU registers of all the tasks. As you can probably tell, you need to have at least

(OS_MAX_TASKS + 1) * 128

bytes of RAM (i.e., data space) for this partition. Because OSFPPart[][] is declared static, your application does not know it exists.

L15.4(5) OSFPInit() tells µC/OS-II about this partition. You might recall that OSMemCreate() breaks the partition into memory blocks (each of 128 bytes) and links these blocks in a singly linked list. If an FPU storage block is needed, we simply need to call OSMemGet() (discussed in OSTaskCreateHook()).

L15.4(6) I decided to change the attributes of OS_TaskStat() to allow it to perform floating-point math. You might wonder why I do this because OS_TaskStat() does not perform any floating-point operations. I did this because you might decide to extend the functionality of OS_TaskStat() through OSTaskStatHook() and possibly perform floating-point calculations. OSFPInit() finds the pointer to the statistic task’s OS_TCB.

L15.4(7) The .OSTCBOpt flag is set indicating that OS_TaskStat() is a task that needs to save and restore floating-point registers because µC/OS-II doesn’t set this option by default.

L15.4(8) I get a storage buffer that holds the contents of the floating-point registers for OS_TaskStat() when OS_TaskStat() is switched out.

L15.4(9) It is always prudent to check for an invalid pointer.

L15.4(10) The pointer to the FPU storage area is saved in the OS_TCB extension pointer, .OSTCBExtPtr. This process allows the context-switch code to know where floating-point registers are saved.

L15.4(11) The function OSFPSave() (see OS_CPU_A.ASM) is called to store the current contents of the FPU registers at the location to which pblk points. It doesn’t really matter what the FPU registers contain when we do this. The important thing to realize is that the FPU registers contain valid values, whatever they are. OSFPSave() is discussed in Section 15.05.05, “OSFPSave(),”.

You should be careful that your code doesn’t generate any floating-point exceptions (e.g., divide by zero) because µC/OS-II will not do anything about them. Run-time exceptions can, however, be avoided by adding range-testing code to your application. In fact, you should make it a practice to check for possible divide by zero and the like.