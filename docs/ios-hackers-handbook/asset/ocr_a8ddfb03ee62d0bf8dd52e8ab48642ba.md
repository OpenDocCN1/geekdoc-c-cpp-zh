```
__text:805FB054 PUSH (R7,LR) ; Push registers
__text:805FB056 MOV R7, SP ; Rd = Op2
__text:805FB058 SUB SP, SP, #4 ; Rd = Op1 - Op2
__text:805FB05A MOV R2, R1 ; Rd = Op2
__text:805FB05C MOVS R1, #0 ; Rd = Op2
__text:805FB05E STR R1, [SP,#0xC+var_4] ; Store to
Mem
__text:805FB060 MOVS R1, #0x37 ; Rd = Op2
__text:805FB062 LDR.W R12, =(sub_805FA5D4+1) ;
__text:805FB066 BLX R12 ; sub_805FA5D4
__text:805FB068 ADD SP, SP, #4 ; Rd = Op1 + Op2
__text:805FB06A POP (R7,PC) ; Pop registers
__text:805FB06A ; End of function sub_805FB054
```

This function makes a single call to `sub_805FA5D4` while passing the constant 0x37. This value is an index into the SBPL *rules* vector and corresponds to the operation network-bind. The value 0x37 as it corresponds to network-bind is defined in the `sbpl1_scm` script embedded in `libsubsbox`. `sub_805FA5D4` is checking the network-bind operation against the current process's profile. (Soon, you'll look at how this check is actually carried out.) The code to check an operation against a profile is tied tightly to the format of the profile, so the next subsection discusses the details of the profile bytecode format.

# How the Profile Bytecode Works

While discussing the SBPL, you learned about the *rules* vector and how the decision tree was used to encode the profile logic. This decision tree is flattened and stored along with the strings and regular expressions to make up the profile bytecode that is passed to the kernel for a custom (that is, not built-in) sandbox. The built-in profiles are in precompiled form in the `sandboxd` daemon. When a process is sandboxed with a built-in profile, the kernel sends a Mach message to `sandboxd` asking for the bytecode. Recall that custom profiles are compiled by `libsandbox` prior to the system call used to initialize the sandbox.

When the kernel receives the profile in bytecode form, it parses the header to extract the regular expressions used in some of the filters. After parsing the regular expressions and storing them for easy access, this regular expression cache and the bytecode are stored in the TrustedBSD process label reserved for the sandbox extension. When an operation checked callback is entered via the TrustedBSD framework, the sandbox first checks if there is a profile associated with the current process. If the process has a profile, the bytecode is retrieved and a number of SBPL operations are evaluated.

The enforcement module starts this evaluation in the decision tree at the node corresponding to the operation being checked. The tree is walked and each transition is chosen based on the filter associated with the node. Continuing