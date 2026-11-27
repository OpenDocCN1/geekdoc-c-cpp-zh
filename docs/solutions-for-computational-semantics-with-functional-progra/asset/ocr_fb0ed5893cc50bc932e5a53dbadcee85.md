```
startState :: [Pattern]
startState = let colours = [minBound..maxBound] in
             [ [c1,c2,c3,c4] | c1 <- colours, c2 <- colours,
                               c3 <- colours, c4 <- colours ]
```

New version of the Mastermind game that uses this:

```
play :: IO()
play = play0 startState
```

```
play0 :: [Pattern] -> IO()
play0 state =
  do
    putStrLn "Give a sequence of four colours from RGBY0"
    str <- getLine
    let guess = string2pattern str
    in do
      if stupid state guess
      then putStrLn "Not very clever"
      else putStrLn "Hmm, clever guess.."
      if guess /= secret
      then let answer = reaction secret guess
      in do
        putStrLn (show answer)
        putStrLn "Please make another guess"
        play0 (updateMM state guess answer)
      else putStrLn "correct"
```

# 5.17

+   (1) To see that ∀x(Ax ∧ Bx) means something stronger than All A are B, consider a model with A = {a}, B = {a, b}. In this model, All A are B is true, but ∀x(Ax ∧ Bx) is false, for b is a counterexample: an element of the domain of discourse that is B but not A.

+   (2) To see that ∃x(Ax → Bx) means something weaker than Some A are B,