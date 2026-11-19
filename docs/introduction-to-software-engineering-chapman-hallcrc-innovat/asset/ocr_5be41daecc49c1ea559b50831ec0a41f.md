# TABLE 4.6 Requirements Traceability Matrix for Our Major Continuing Software Engineering Project

| Requirement | Design | Code | Test |
| :--- | :--- | :--- | :--- |
| 1. Intel-based | Y | | |
| 2. Windows 8 | Y | | |
| 3. Windows 8 UI | Y | | |
| 4. Consistent with Excel 14.0 | Y | | |
| 5. System one size only | Y | | |
| 6. 400 MB system | | | |
| 7. 500 MB disk space | | | |
| 8. CD | | | |
| 9. Includes installation | Y | | |
| 10. No decompression utility | Y | | |
| 11. One input file at a time | Y | | |
| 12. Size of each function | Y | | |
| 13. Size of each file | Y | | |
| 14. Size of system | Y | | |
| 15. Compute totals | Y | | |
| 16. Develop std for C, C++, Ada | Y | | |
| 17. Batch-oriented system | Y | | |
| 18. Precisely defined LOC | Y | | |
| 19. Measure separately | Y | | |
| 20. No error checking of input | Y | | |
| 21. Front end in C or C++ | Y | | |
| 22. Batch processing | Y | | |
| 23. File names limited to 32 char. | Y | | |
| 24. Wild cards can be used | Y | | |
| 25. Dead code ignored | N | | |
| 26. No special compilers needed | Y | | |

You might have wondered if we need to make an explicit link to a spreadsheet program such as Microsoft Excel or if the output can be obtained by using various DLLs from the Microsoft library. Of course, if the requirements say one thing, and changing them might cause difficulty.

However, if we illustrate the feasibility of using these DLL components in a design review, it is possible that a potential client may allow the requirements to be changed. Changing of system requirements is common in the market-driven software world.

You should also note that some of the issues involves setting standards and, as such, have not been considered at this point in the design process. Other requirements cannot be fully addressed in the design at this time. We leave the design of the installation subsystem to the exercises. For example, we cannot precisely determine the size of the complete system at this time. The size of the software tools that we intend to use can be determined accurately, because these software tools already exist.

We will consider the detailed design of our software system in the next section.

As we did in Section 4.18, this section will close with the following two changes to the requirements for the major project. You will be asked to modify the design to reflect the new requirements in the exercises.