# 8.7

```
cnINT :: CN -> World -> Entity -> Bool
cnINT Girl = iGirl
cnINT Princess = iPrincess
intensCN :: CN -> IEntity -> IBool
intensCN = iProp . cnINT
```

# 8.8

```
npINT :: NP -> World -> (Entity -> Bool) -> Bool
npINT np = \\ i -> intNP np
intensNP :: NP -> (IEntity -> IBool) -> IBool
intensNP = iPropToB . npINT
```

# Solutions to Exercises from Chapter 9

```
module SolP where

import P
```

# 9.1

```
immdominance :: ParseTree a b -> Rel Pos
immdominance t = [ (p,q) | (p,q) <- properdominance t,
                     not (any (inbetween p q) (pos t)) ]
where inbetween p q r = (p,r) 'elem' (properdominance t)
    && (r,q) 'elem' (properdominance t)
```