Unfortunately, that is not the case for most of the system executables. In fact, they tend to have more permissive profiles. This might result in failed function invocations when testing the payload with the test harness.

Finally, as long as the ROP gadgets come from system libraries, it is always possible to tweak the testing harness to link against the specific library. Unfortunately, if the selected gadgets reside inside the main binary, it is not possible to debug it using this methodology.

# Examples of ROP Shellcode on iOS

In this section we show and comment on two typical examples of ROP shellcodes on iOS.

The first payload was used for the PWN20WN competition in 2010 to exfiltrate the content of the SMS database, and it is a good example of ROP-only shellcode.

iOS prior to 4.3.4. It was used as part of the jailbreakme.com v3 exploit for iOS prior to 4.3.4. It is a great example of how to minimize ROP payload and use it as a pivot to trigger a kernel vulnerability.

# Exfiltrate File Content Payload

This payload is based on binaries from iOS 3.1.3 for iPhone 3GS. The first thing that it does is gain control of the stack pointers and various other registers. In fact, at the beginning of the shellcode execution, the only register under the attacker’s control was r0, which pointed to a 40-byte-long buffer:

```
// 3298d162      6a07      ldr  r7, [r0, #32]
// 3298d164      f8d0d028  ldr.w  sp, [r0, #40]
// 3298d168      6a40      ldr  r0, [r0, #36]
// 3298d16a      4700      bx   r0
```

Knowing that r0 and its content are under an attacker’s control, the payload sets r7 to point to another attacker-controlled location that will pose as a stack frame. The stack pointer points to arbitrary memory because it is past the 40 bytes under attacker control, therefore the attacker needs another gadget to set it properly.

This is achieved by storing the address 0x328c23ee into r0, which is called in the last instruction. The second gadget looks like this:

```
// 328c23ee      f1a7d000  sub.w  sp, r7, #0
// 328c23f2      bd80      pop  {r7, pc}
```

This effectively moves the content of r7 into the stack pointer and thus sets the stack to an attacker-controlled location. From here on the instruction pointer is retrieved from the ROP payload supplied by the attacker.