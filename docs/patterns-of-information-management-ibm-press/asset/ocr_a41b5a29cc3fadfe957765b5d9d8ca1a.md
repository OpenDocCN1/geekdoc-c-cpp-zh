+   • Delete—Either remove the information from the information collection or mark it as removed so the information processes can no longer use it.

The implementation of an operation shown in Figure 5.3 makes use of the information protection pattern groups described in Chapter 8, “Information Protection.” The INFORMATION PROBES can record the request and the response or monitor for exceptional conditions. An INFORMATION GUARD validates that the information process is allowed to access the information on the request, and another information guard may prune or mask the results on the response. INFORMATION REENGINEERING STEPS transform the request before calling the information collection, and transform the result to create an appropriate form for the information process.

![](bbox=[0.093, 0.335, 0.715, 0.885])

Figure 5.3 Inside an information service.