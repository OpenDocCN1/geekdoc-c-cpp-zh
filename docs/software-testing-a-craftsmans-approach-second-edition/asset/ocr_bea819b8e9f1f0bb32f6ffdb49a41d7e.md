these integration sessions would be empty. Bottom-up pairwise integration starting with isLeap, then lastDayOfMonth, ValidDate, and GetDate would be useful. The pairs involving Main and GetDate, IncrementDate, and PrintDate are all useful (but short) sessions. Building stubs for ValidDate and lastDayOfMonth would be easy.

# 13.5.2 Call Graph Based Integration

Pairwise integration based on the Call Graph in Figure 13.16 is an improvement over that for the decomposition based pairwise integration. Obviously there are no empty integration sessions because edges refer to actual unit references. There is still the problem of stubs. Sandwich integration is appropriate because this example is so small. In fact, it lends itself to a build sequence. Build 1 could contain Main and PrintDate. Build 2 could contain Main, IncrementDate, lastDayOfMonth, and IncrementDate in addition to the already present PrintDate. Finally, Build 3 would add the remaining units, GetDate and ValidDate.

Neighborhood integration based on the Call Graph would likely proceed with the neighborhoods of ValidDate and lastDayOfMonth. Next, we could integrate the neighborhoods of GetDate and IncrementDate. Finally, we would integrate the neighborhood of Main. Notice that these neighborhoods form a build sequence.

# 13.5.3 MM-Path Based Integration

Because the program is data-driven, all MM-Paths begin in and return to the main program. Here is the first MM-Path for May 27, 2002 (there are others when the main program calls PrintDate and IncrementDate).

```
Main (1, 2)
  msg1
  GetDate (34, 56, 57, 58, 59, 60, 61, 62, 63, 64, 65, 66)
    msg7
    validDate (35, 36, 37, 39, 40, 41, 42))
      msg6
      lastDayOfMonth (21, 22, 23, 24, 32, 33)point of message quiescence
      ValidDate (43, 45, 46, 47, 48, 50, 51, 52, 54, 55)
  GetDate (67)
Main (3)
```

Notice that the statement fragment sequences (Figures 13.13 and 13.14) identify full paths from source to sink nodes. This is direct at the point of message quiescence; at the other units, the pair of node sequences must be concatenated to get the full source to sink path. We are now in a strong position to describe how many MM-Paths are sufficient: the set of MM-Paths should cover all source-to-sink paths in the set of units. When loops are present, condensation graphs will reduce result in directed acyclic graphs, thereby resolving the problem of potentially infinite (or excessively large) number of paths.