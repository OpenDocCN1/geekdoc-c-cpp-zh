```
appendSuffixY :: [Phoneme] -> [Phoneme] -> [Phoneme]
appendSuffixX stem suffix = stem ++ map (vh (vow stem)) suffix
where
vow = head . filter (’elem’ yaelmaniVowels)
hi = fValue High
vh p p’ | hi p == hi p’ = (fMatch Back (fValue Back p)
. fMatch Round (fValue Round p)) p’
| otherwise = p’
```

# Solutions to Exercises from Chapter 4

```
module SolFSynF where

import Data.List
import FSynF
```

4.1

+   column -> A | B | C | D | E | F | G | H | I | J
+   row -> I | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10
+   attack -> column row
+   ship -> battleship | frigate | submarine | destroyer
+   reaction -> missed | hit ship | sunk ship
+   turn -> attack reaction
+   surrender -> attack defeated
+   game -> surrender | turn game