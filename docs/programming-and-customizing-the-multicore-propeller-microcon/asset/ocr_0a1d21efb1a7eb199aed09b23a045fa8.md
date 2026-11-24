```
PUB Stop
    "Stop blinking,
if cog
    ' If cog is not zero
cogstop(cog - 1)
    ' Stop cog & set cog to zero
```

```
PUB Blinker(pin, delayAddr) | t   " Method blinks light
" Updates rate based on value in parent objects variable at
" delayAddr.
t := cnt                          ' Current cnt register -> t variable
dira[pin] := 1                    ' Set I/O pin to output
repeat                            ' Repeat loop
waitcnt(t += long[delayAddr])     ' Delay from parent object's var
!outa[pin]                        ' Invert I/O pin output state
```

# FORGOTTEN LITERAL # INDICATOR FOR ASSEMBLY LANGUAGE CODE

In Propeller assembly language, a line of code can have a label, and then a line of code elsewhere in the program can use that label to make the program "jump to" that label and continue executing code from there. The most rudimentary example of this is to label one line of code with :loop, then later in the code, another line uses the jump-to address (jmp) instruction to send the program back to the :loop label. The command should read jmp #:loop, and the # literal indicator causes program execution to jump to the instruction at the Cog RAM address of :label. A common mistake is to simply type jmp :loop instead. If the literal indicator gets left out, the contents of the actual machine language instruction (a binary value that corresponds to add count, #1 in the following example) instead becomes the COG RAM jump target address, and the program wanders off somewhere unexpected.

```
:loop add count, #1
wrlong count, addr
jmp #:loop
```

# Assembly Language Example

As an aside, Asm Cog Example.spin has an assembly language routine that counts and rapidly updates a Spin variable named asmCt. When cognew launches an assembly routine into a cog, the first argument is the address of a label where the cog should start executing assembly language code. The address of the first line of assembly code that should be executed in Asm Cog Example.spin is @asmCounter. The second parameter is typically the address of a Spin variable in Main RAM that will be used for information exchange between the assembly code and the Spin code. The value in the second parameter gets copied to the cog's par register, which is accessible to the assembly code. In this case, the second parameter is @asmCt. The Spin code expects the assembly code to update its asmCt variable with each repetition of its counting loop, and the cog executing the Go method displays the value once per second.