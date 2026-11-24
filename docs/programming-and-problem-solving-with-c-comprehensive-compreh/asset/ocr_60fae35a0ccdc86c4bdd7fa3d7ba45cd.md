```
int* intPtr;           // Defines an int pointer variable
intPtr = new int;      // Creates a new Int variable and stores its
                       // address in intPtr
PatientRec* patientPtr = new PatientRec; // Defines a PatientRec
                       // pointer variable, creates a new variable
                       // of type PatientRec, and stores its address in
                       // the PatientRec pointer variable
PatientRec* patientArray = new PatientRec[4]; // Defines an array of 4 variables of type
                       // PatientRec and stores the base address into
                      // patientArray
*intPtr = 250;         // Stores 250 into variable whose address
                       // is in intPtr
patientPtr -> idNum = 3245; // Sets idNum field of the PatientRec struct
                       // whose address is in patientPtr to 3245
patientPtr -> height = 64;  // Sets height field to 64
patientPtr -> weight = 114; // Sets weight field to 114
patientArray[3] = *patientPtr; // Stores what patientArray points
                       // to in patientArray[3]
patientArray[3].weight = 120; // Changes weight field of
                       // patientArray[3] to 120
```

FIGURE 14.1 pictures memory after the effect of executing this code segment. Note that the contents of the struct to which patientPtr points have not been changed. What patientPtr points to was stored in the array, not a copy of the pointer.

![](bbox=[0.32, 0.5, 0.68, 0.9])