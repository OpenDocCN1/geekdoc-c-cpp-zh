
testing the “glueware” used to combine these utilities. It is clear that black-box testing is a natural choice for most of our system.

What about white-box testing? This method appears to be especially appropriate when there are many execution paths and complex internal logic. This seems to characterize the software intended to provide an interface to the operating system for the linking of the names of input files to later routines in the program. Recall that this was to be done by means of command-line arguments. The requirement to allow wild cards in the input file names and to treat multilevel directories properly suggests a complexity that makes checking each path especially important.

Of course some object-oriented methods must be applied to the back end of the system. It seems as if the main questions to be answered about this subsystem’s correctness are the completeness of the member functions of the appropriate classes and the proper assignment of default values to member functions.

This section will close with the following two changes to the requirements for the major project. You will be asked to modify the testing and integration processes in order to reflect the new requirements in the exercises. The first change is that the customer now wants a web-based user interface instead of one that is PC based. What changes need to be made to the testing and integration processes? The second change is that the customer now wants to use a cloud for data storage instead of one that is PC based. What changes need to be made to the testing and integration process?

## 6.18 INTEGRATING THE MAJOR SOFTWARE PROJECT

We will now apply the techniques of software integration to the large running software example that we have been considering throughout this book. The assumption is that all the modules have been tested individually and that all have passed their tests.

In order to avoid writing a large number of artificial drivers or stubs, we will follow an integration approach that is a hybrid of top-down and bottom-up techniques. We will start with a top-down approach. The interface will be checked to see if the file names are properly handled. Each input source code file will be checked to see if the first subsystem recognizes the files and the appropriate directories. This is little removed from the testing techniques that we would apply to this subsystem if we tested it by itself.

Once we have tested the initial subsystem properly and linked to the operating system by means of command-line arguments, we will then begin linking the analysis subsystem modules in groups. Naturally, we will consider each of the analysis tools as a single entity for the purpose of software integration.

There is one point to be discussed before we begin. MS/DOS has a facility to connect the output of one executable file to the input of another using pipes, in much the same way that UNIX allows the pipe method of interprocess communication. Commands such as

```
type file.txt |more
```

allow multiple actions to take place with simple commands. It is conceivable that we could link file analysis tools by using a command such as

```
dir \analysis1 | analysis2 > outfile.xls
```

where outfile.xls is a spreadsheet input file. We choose not to do this because the system is very fragile in the sense that the entire process will terminate if there is an unexpected error in one of the component processes. We will develop the code incrementally using more program-oriented linking to make an entity.

The integrated system grows incrementally. The first modules we link in to our desired system are those in the subsystem to analyze C source code files. We develop the glueware to bridge any gaps between what is produced by the subsystem we developed to interface to the operating system and the analysis tool we use for C programs. This is tested in the most rudimentary way, using a set of test files that was used for unit testing and checking that the software runs to completion and produces the same output. Our primary concern is the appearance of two different functions named main(), one in the initial subsystem and the other in the software tool for analyzing C programs. The easiest thing to do is to rename the main() function in the downloaded utility software system. A name such as C_main() might be appropriate as the new name.

Precisely the same steps must be followed in order to integrate the other software utilities into an entire package. This again is a top-down approach to software integration.

The integration of the object-oriented portion of the software into the entire system will be done from the other direction. The bottom-up approach will be followed, linking the output to a spreadsheet.

Finally, the two collections of software modules connect, then mesh together, and we have a complete system.

The completed requirements traceability matrix is given in Table 6.7. Note that we can now measure the size of our system to see if it fits on a floppy disk and the executable file satisfies the one-megabyte limitation. (Of course, it did not. We eliminated this requirement when our customer asked for a graphical, web-based user interface.)

From a project management perspective, we should also do a status check. Are we ahead of schedule (unlikely), behind schedule (likely), or approximately on target? Have there been any unpleasant surprises, any portions of the system that were more difficult than we expected? Does any portion of the system require extra attention, perhaps additional resources? Have technology or market pressures rendered any portion of the system obsolete? (Recall that we did this status check earlier.)

As was the case with Section 6.17, this section will close with the following two changes to the requirements for the major project. You will be asked to modify the testing and integration processes in order to reflect the new requirements in the exercises. The first change is that the customer now wants a web-based user interface instead of one that is PC based. What changes need to be made to the testing and integration processes? Are any new tools needed? The second change is that the customer now wants to use a cloud for data storage instead of one that is PC based. What changes need to be made to the testing and integration process? Are any new tools needed?

| Requirement | Design | Code | Test |
|---|---|---|---|
| 1. Intel-based | Y | Y | Y |
| 2. Windows 8.1 | Y | Y | Y |
| 3. Windows 8. UI | Y | Y | Y |
| 4. Consistent with Excel 14.0 | Y | Y | Y |
| 5. System one size only | Y | Y | Y |
| 6. One MB system | * | * | * |
| 7. One MB disk space | * | * | * |
| 8. One 1.44 MB floppy disk | * | * | * |
| 9. Includes installation | Y | Y | Y |
| 10. No decompression utility | Y | Y | Y |
| 11. One input file a time | Y | Y | Y |
| 12. Size of each function | Y | Y | Y |
| 13. Size of each file | Y | Y | Y |
| 14. Size of system | Y | Y | Y |
| 15. Compute totals | Y | Y | Y |
| 16. Develop std for C, C++, Ada | Y | Y | Y |
| 17. Batch-oriented system | Y | Y | Y |
| 18. Precisely define LOC | Y | Y | Y |
| 19. Measure separately | Y | Y | Y |
| 20. No error checking of input | Y | Y | Y |
| 21. Front end in C or C++ | Y | Y | Y |
| 22. Batch processing | Y | Y | Y |
| 23. File names limited to 32 char. | Y | Y | Y |
| 24. Wild cards can be used | Y | Y | Y |
| 25. Dead code ignored | | | |
| 26. No special compilers needed | Y | Y | Y |

## SUMMARY

Testing strategies for classes are different from those for testing ordinary procedurally developed programs. Some common techniques for testing object-oriented programs and classes are encapsulation, minimalization, exhaustion of a depth, inheritance, and interactive methods.

Software testing can be white box or black box, depending on whether the details of the source code are used to determine the test cases or just the module interfaces.

Software integration is the process of combining modules, objects, subsystems, and/or COTS products to make complete systems. Integration can also proceed in a top-down manner, in which case lower-level modules must be stubbed in.

On the other hand, bottom-up software integration requires creation of higher-level drivers. Hybrid approaches to software integration are also possible.

Regression testing is the process of ensuring that changes made to fix one software fault do not incur other faults. It is essential during software integration.
