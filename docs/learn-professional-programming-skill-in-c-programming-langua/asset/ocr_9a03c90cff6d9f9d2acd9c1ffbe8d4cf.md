three services for different operations. Following is the details of these services:

| Service No | Descriptions and Input Values | Output |
| :--- | :--- | :--- |
| 0x00 | This service waits until a next key is pressed at the keyboard.

**Input Value:**
AH = 0x00 | |
| 0x01 | This service is used to check the keyboard keys availability. When any key is pressed from the keyboard then it returns true.

**Input Value:**
AH = 0x01 | If no key is pressed from the keyboard then it returns 0 to the low-order byte register AL i.e. AL = 0. |
| 0x02 | This service is used to return the current shift key status either it is available or not. The shift keys are Right Shift key, Left Shift key, Ctrl key, Alt key, Scroll Lock key, Num Lock key, Caps Lock key and Insert key. | When any shift key is ON then this service returns the hexadecimal value for that key to the Low-order byte register AL. For example:

When the Right Shift key is ON then it returns AL = 0x01
When the Left Shift key is ON then it returns AL = 0x02
When the Ctrl key is ON then it returns AL = 0x04
When the Alt key is ON then it returns AL = 0x08 |