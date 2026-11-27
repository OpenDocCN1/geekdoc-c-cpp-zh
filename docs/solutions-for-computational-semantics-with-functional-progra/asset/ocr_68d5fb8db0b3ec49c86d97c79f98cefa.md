```
str :: Ord a => [a] -> [a]
str [] = []
str xs = x : str (delete x xs)
    where x = minList xs
```

# 3.16

```
averageLength :: String -> Rational
averageLength sonnet = average (map f (words sonnet))
    where f = length . filter (`notElem` "?;,.")
```

# 3.17

```
sublist :: Ord a => [a] -> [a] -> Bool
sublist [] [] = True
sublist xs [] = False
sublist xs (y:ys) = prefix xs (y:ys) || sublist xs ys
```

# 3.18 The type of vh is Char -> Char.

# 3.19

```
data DeclClass = One | Two | Three | Four | Five

swedishPlural :: String -> DeclClass -> String
swedishPlural d = case d of
    One -> init noun ++ "or"
    Two -> init noun ++ "ar"
    Three -> if (last noun) `elem` swedishVowels
        then noun ++ "r"
        else noun ++ "er"
    Four -> noun ++ "n"
    Five -> noun
```