![](bbox=[0.29, 0.09, 0.75, 0.33])

+   13. Click Finish
+   14. Create a new C++ source file (Project -> Add New Item... -> C++ File (.cpp)) and Name it Exercise
+   15. Open Windows Explorer or My Computer
+   16. Locate the folder that contains the above project: BusMath. Open its Debug folder and copy the BusMath.lib file. Display the contents of the BusMathTest1 folder and open the BusMathTest1 folder inside of it. Notice that it contains Exercise.cpp. Paste the BusMath.lib file in the same folder that contains Exercise.cpp
+   17. From the BusMath project, copy the bmcalc.h header file. Still in Windows Explorer or My Computer, paste bmcalc.h in the same folder that contains BusMath.lib and Exercise.cpp
+   18. Back in Visual Studio, to add the library to the current project, on the main menu, click Project -> Add Existing Item. In the Files of Type combo box, select All Files
+   19. In the list of files, click BusMath.lib

![](bbox=[0.29, 0.59, 0.74, 0.8])

+   20. Click Open
+   21. Type the following in the empty Exercise.cpp file

```
```cpp
#include <iostream>
#include "bmcalc.h"
using namespace std;
```
```