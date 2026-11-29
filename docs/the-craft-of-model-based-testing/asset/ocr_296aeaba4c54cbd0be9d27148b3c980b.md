# Table 9.4 Pre- and Postconditions of the Second Try Use Cases

| EEUC- | Precondition | Postcondition |
|---|---|---|
| 1a | s2: Door is closed | s6: Door is opening |
| 1b | s6: Door is opening | s1: Door is open |
| 2a | s1: Door is open | s5: Door is closing |
| 2b | s5: Door is closing | s2: Door is closed |
| 3 | s5: Door is closing | s3: Door is stopped going down |
| 4 | s3: Door is stopped going down | s5: Door is closing |
| 5 | s6: Door is opening | s4: Door is stopped going up |
| 6 | s4: Door is stopped going up | s6: Door is opening |
| 7 | s5: Door is closing | s6: Door is opening |

+   - EEUC-1a: A fully closed door begins to open with a control device signal.
+   - EEUC-1b: An opening door reaches the end of the up track.
+   - EEUC-2a: A fully open door begins to close with a control device signal.
+   - EEUC-2b: A closing door reaches the end of the down track.
+   - EEUC-3: While door is closing, a control device signal occurs. The door stops.
+   - EEUC-4: After being stopped while closing, a control device signal occurs. The door continues closing.
+   - EEUC-5: While door is opening, a control device signal occurs. The door stops.
+   - EEUC-6: After being stopped while opening, a control device signal occurs. The door continues opening.
+   - EEUC-7: The light beam is crossed while door is closing. The door stops and then reverses direction.

The user story that could not be represented by a chain of first try use cases can now be represented as follows: “A fully open door is closed with a control device signal (EEUC-2a). While it is closing, the light beam sensor is tripped. The door stops, and immediately starts to open (EEUC-7). The user touches a control device, and the door stops on the way up (EEUC-5). After a second control device touch, the door continues opening (EEUC-6). Eventually, the end of the up track is reached, and the door stops in the fully open position (EEUC-1b).”

# 9.3.2.2.2.2 Directed Graph of EEUCs (Second Try)

Figure 9.15 is a directed graph of the second try EEUCs. Notice we no longer have isolated use cases.