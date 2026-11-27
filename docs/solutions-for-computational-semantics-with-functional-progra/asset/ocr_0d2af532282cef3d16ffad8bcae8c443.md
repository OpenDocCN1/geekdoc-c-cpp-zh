```
module SolMCWPL where
import Model
import MCWPL
```

# 6.2

The expression (passivize admire) G checks whether the pair (Unspec,G) is in the denotation of admire, and it is not. However, we want to infer that (Unspec,G) is in the relation if (x,G) with some entity x is in the relation. Up to now, our implementation does not know how to do this inference, so we need to tell it. One way to do that is to build the closure of a relation under moving from some entity x to Unspec:

```
unspecClose :: [(Entity,Entity)] -> [(Entity,Entity)]
unspecClose r = r ++ [ (Unspec,y) | x <- entities,
 y <- entities,
 (x,y) `elem` r ]
++ [ (x,Unspec) | x <- entities,
 y <- entities,
 (x,y) `elem` r ]
```

Then we can define a relation like admire as follows:

```
admire = curry ('elem` (unspecClose [(x,G) | x <- entities, person x]))
```

# 6.3

```
passivize :: ThreePlacePred -> TwoPlacePred
passivize r \ x y -> r Unspec x y
```