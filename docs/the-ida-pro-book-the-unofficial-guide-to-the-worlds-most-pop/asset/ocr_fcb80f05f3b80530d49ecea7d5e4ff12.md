From the process list, users can dump a process’s memory image to a file or utilize the PE Sniffer utility to determine what compiler was used to build the executable or whether the executable was processed by any known obfuscation utilities. The Tools menu offers similar options for analysis of disk files. Users can view a file’s PE header fields by using the embedded PE Editor utility, which also allows for easy modification of any header values. Modification of PE headers is often required when attempting to reconstruct a valid PE from an obfuscated version of that file.

![](bbox=[0.25, 0.25, 0.78, 0.46])

# PEiD

PEiD<sup>5</sup> is another Windows tool whose primary purposes are to identify the compiler used to build a particular Windows PE binary and to identify any tools used to obfuscate a Windows PE binary. Figure 2-2 shows the use of PEiD to identify the tool (ASPack in this case) used to obfuscate a variant of the Gobot<sup>6</sup> worm.

![](bbox=[0.23, 0.68, 0.7, 0.84])

Figure 2-2: The PEiD utility

+   5. See http://Pepid.info/.
+   6. See http://securityresponse.symantec.com/security_response/writeup.jsp?docid=2003-112112-1102-99.