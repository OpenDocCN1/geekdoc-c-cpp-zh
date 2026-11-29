step 1-Press the "F" key with the command key held down. This is the MacWrite II command to bring up the Find dialog box.
step 2-Press the "B" key and then the "<" key. This enters the text pattern for MacWrite II to find.
step 3-Press the "enter" key. This starts the search.
step 4-Search in the rectangle with upper-left corner at (11,44) and lower-right corner at (580,268) for the pixel pattern of a highlighted "B<". The algorithm assumes the document window to be a certain size and location. A more sophisticated algorithm could work without this assumption.
step 5-Remember the location of the highlighted "B<".
step 6-Search in the MacWrite II document window for the pixel pattern of a ">".
step 7-Click the mouse at the location of the highlighted "B<". This selects the document window.

step 8-Click the mouse a bit down and to the right of where "*" was found. This places the text cursor after the ">".
step 9-Press delete key. This deletes the ">" from the MacWrite II document.
step 10-While holding the shift key down, click the mouse a bit right and down from where the highlighted "B<" was found. This selects all the text to be changed to bold.
step 11-Press the "B" key with the command key held down. This bolds the selected text.
step 12-Press the left arrow key. This unselects the text and puts the text cursor at the left edge of the boldfaced text.
step 13-Press the delete key twice. This deletes the "B<" from the MacWrite II document.

highlighted "B<" =

![](bbox=[0.39, 0.42, 0.48, 0.49])

">" =

![](bbox=[0.56, 0.44, 0.66, 0.47])

Figure 23. A device-level algorithm that changes text in MacWrite II surrounded by "B<" and ">" to bold.

a search and replace feature that can change the style of all occurrences of a certain string of text, but it has no way to search for all text that is between "B<" and ">".

A device-level algorithm that automates this task is shown in Figure 23. This algorithm can be implemented with two triggers. The first trigger manipulates MacWrite II into searching for the text string "B<" as specified by steps 1-3 of the algorithm. The second trigger waits for the completion of a successful search, finds the pixel representations of the highlighted "B<" and the ">" on the computer display, and then uses this information to bold the enclosed text and remove "B<" and ">" as specified in steps 4-13.

![](bbox=[0.04, 0.66, 0.3, 0.8])

Figure 24. Clicking on a flag's current state records a test that will succeed if the flag is in that state (in this case FALSE) when the Triggers program is run. The labels on the flags can be set by the user.

After loading the document into MacWrite II, the user toggles into programming mode and starts recording the trigger condition steps of the first trigger. A flag is needed to insure that this trigger will not repeatedly fire so the user clicks on one of the flags to record that the flag should be FALSE (Figure 24). The user then records steps 1-3 into the action steps of the trigger and then one additional step that changes the state of the flag to TRUE.