| ct | Html | Char | Dec | Nx | Oct | Html | Char | Dec | Nx | Oct | Html |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 10 | NUL | | 43 28 053 | &43; | + | 86 56 126 | &86; | |
| 11 | SOH | 44 2C 054 | &44; | , | 87 57 127 | &87; | |
| 12 | STX | 45 2D 055 | &45; | - | 88 58 130 | &88; | |
| 13 | ETX | 46 2E 056 | &46; | . | 89 5A 132 | &89; | |
| 14 | EOT | 47 2F 057 | &47; | / | 90 5A 132 | &90; | |
| 15 | ENQ | | | | 91 5B 133 | &91; | |

So, when a user presses the key that carries the number 0 and at the same time a close parenthesis, depending on whether shift is pressed or not (based on the statement of Line 50), either a close parenthesis “)” or a 0 will be recorded (examine the code within Line 48 and 52). With the (GetAsyncKey(0x10)) function on Line 50, the program verifies whether the shift key is being pressed or not and if it is and 0 is being pressed along with it then the close