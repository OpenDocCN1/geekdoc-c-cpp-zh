For example, in a three-rotor machine, the first rotor might substitute $A \gg E$, the second rotor might substitute $E \gg K$, and the third rotor might substitute $K \gg Y$. Therefore, after encryption, $A$ will become $Y$. To protect data frequency analysis, some of the rotors shift after each output. In rotor machine encryption, a combination of several rotors and shifting of $n$ number of rotors leads to a $26^n$. A large number of combinations makes it harder to break the code.

# 3.3 Systematization

It is relatively straightforward to create a machine to perform simple substitution in monoalphabetic algorithms. However, it is challenging to create a machine that can perform polyalphabetic substitutions. In the case of the rotor machine, the idea is to change the wiring of the machine with each keystroke. The wiring is placed inside a rotor. After a keystroke, the rotor is rotated with a gear. Therefore, a keystroke that outputs an $S$ might generate an $A$ the next time. Hence, for every keystroke a new substitution takes place.

# 3.4 Algorithm

+   Step 0: Select how many rotors will be used and make the rotors ready by placing 26 unique random character pairs.
+   Step 1: To encrypt, for each character in the alphabet set, for each rotor, find the match from the rotor pair sequentially. After each encryption, rotate the rotors accordingly.
+   Step 2: To decrypt, apply the same procedure of step 1, with reverse sequential order of the rotors.

# 3.5 Implementation

```
#include <iostream>
#include <queue>
#include <vector>
#include <cstdlib>
#include <string>
using namespace std;

typedef pair<int, int> Rotor_Pair;
class Enigma {
```