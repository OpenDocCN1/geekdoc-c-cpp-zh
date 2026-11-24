```
setformants(400, 850, 2800, 3750)
aa := 10
ga := 20
v.go(20)
v.go(80)
```

```
setformants(730, 1050, 2500, 3480)
aa := 20
ga := 30
v.go(50)
v.go(rnd(200, 1000))
```

```
aa := 0
ga := 0
v.go(100)
```

```
PUB done
return v.empty
```

```
PRI setformants(s1, s2, s3, s4)
f1 := s1 * 100 / 1953
f2 := s2 * 100 / 1953
f3 := s3 * 100 / 1953
f4 := s4 * 100 / 1953
```

```
PRI rnd(low, high)
return low + ||(?cnt // (high - low + 1))
```

# Summary

I hope you had fun reading this chapter and running the example programs. Speech synthesis is a uniquely challenging and rewarding endeavor. It's fascinated me for a long time, and after writing this chapter, I just want to jump back in again and spend a few more months writing more code to speak numbers, units, and who knows what else. I know that if I got into it again, I'd probably gain all kinds of new knowledge that would further my understanding of how speech works and how it can be done even more efficiently. You can do this yourself, if you have the interest and patience. It would be a fun time!