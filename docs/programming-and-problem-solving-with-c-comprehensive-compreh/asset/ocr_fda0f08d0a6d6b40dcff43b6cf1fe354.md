![](bbox=[0.126, 0.093, 0.725, 0.163])

Call 1: **listPtr** points to the node containing 45 and is not **NULL**. Execution of this call pauses until the recursive call with the argument **listPtr->link** has been completed.
Call 2: **listPtr** points to the node containing 78 and is not **NULL**. Execution of this call pauses until the recursive call with the argument **listPtr->link** has been completed.
Call 3: **listPtr** points to the node containing 1066 and is not **NULL**. Execution of this call pauses until the recursive call with the argument **listPtr->link** has been completed.
Call 4: **listPtr** points to the node containing 1492 and is not **NULL**. Execution of this call pauses until the recursive call with the argument **listPtr->link** has been completed.
Call 5: **listPtr** is **NULL**. Execution of this call is complete. Control returns to the preceding call.
Call 4: **listPtr->component** (which is 1492) is printed. Execution of this call is complete. Control returns to the preceding call.
Call 3: **listPtr->component** (which is 1066) is printed. Execution of this call is complete. Control returns to the preceding call.
Call 2: **listPtr->component** (which is 78) is printed. Execution of this call is complete. Control returns to the preceding call.
Call 1: **listPtr->component** (which is 45) is printed. Execution of this call is complete. Because this is the nonrecursive call, execution continues with the statement immediately following **RevPrint(listPtr)**.
**FIGURE 18.5.** shows the execution of the **RevPrint** function. The parameters are pointers (memory addresses), so we use → 45 to mean the pointer to the node whose component is 45.