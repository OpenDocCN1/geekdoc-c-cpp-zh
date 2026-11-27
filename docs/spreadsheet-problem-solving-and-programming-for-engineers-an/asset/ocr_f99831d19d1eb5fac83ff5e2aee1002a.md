| | A | B | C |
|---|---|---|---|
| 1 | Hysys Test | | |
| 2 | Feed Flow | 100 | kmol/h |
| 3 | | 0.0278 | kmol/s |
| 4 | Feed Composition - mole fraction | 0.35 | 2-propanol |
| 5 | | 0.3 | acetone |
| 6 | | 0.35 | water |
| 7 | | | |
| 8 | Liquid Flow | 91.68 | kmol/h |
| 9 | | 0.0255 | kmol/s |
| 10 | Liquid Composition - mole fraction | 0.363 | 2-propanol |
| 11 | | 0.272 | acetone |
| 12 | | 0.365 | water |
| 13 | | | |
| 14 | Vapor Flow | 8.32 | kmol/h |
| 15 | | 0.0023 | kmol/s |
| 16 | Vapor Composition | 0.211 | 2-propanol |
| 17 | | 0.608 | acetone |
| 18 | | 0.181 | water |

FIGURE 12.56 Spreadsheet layout for Hysys test.

The layout of the spreadsheet is shown in Figure 12.56.
You will see that we Dim several local variables as object types from the Hysys
library. An example is the Feed object as a ProcessStream in Hysys. After
setting the Hysys case, the Set commands assign the process streams to local
object variables. Then, the feed flow rate is transferred from the FeedFlow cell on
the spreadsheet (cell B3, kmol/s units) to the simulation. The Feed compositions
(cells B4:B6) are transferred. Because Hysys updates changes automatically, any
transmissions back to the simulation are dealt with immediately. Similar software
packages, e.g., the Aspen Plus product, require that we "run" the simulation
each time we make a change. At this point, the code obtains the values for the
Liquid and Vapor streams and returns these to the corresponding cells on the
spreadsheet.

If we change the values in the adjustable cells shown in Figure 12.56, we can
then use a Hysys Link on-sheet button to run the HysysLink Sub, as shown in
Figure 12.57, the results on the spreadsheet readjust with very little delay.

Of course, there is more detail involved in setting up this Hysys simulation.
We do not take the time to go into that here because it isn't our point of emphasis.
With this second example, we have illustrated how another object-oriented software
package can be interfaced with Excel using VBA and the object library of
that package.