# 8.4 Common Examples

```
type MobRefInt =
[
  get=/[Agent /Int]
  set=/[Agent Int Sig]
  mig=/[Agent Site Sig]
]

def mobRefInt (s:Site) : MobRefInt =
(
  new get:^[Agent /Int]
  new set:^[Agent Int Sig]
  new mig:^[Agent Site Sig]

  agent refIntAg =
  (
    new contents:^Int
    run contents!0
    migrate to s

    ( get?*[a:Agent res:[Int] =
      | set?*[a:Agent v:Int c:Sig] =
        contents?_ = (contents!v | res&a!v)
      | set?*[a:Agent v:Int c:Sig] =
        contents?_ = (contents!v | c&a![])
      | mig?*[a:Agent s:Site c:Sig] =
        migrate to s c&a![]
    ) in
    [
      get = \[a:Agent res:[Int] = get&refIntAg![a res]
      set = \[a:Agent v:Int c:Sig] = set&refIntAg![a v c]
      mig = \[a:Agent s:Site c:Sig] = mig&refIntAg![a s c]
    ]
  )
)

```

Figure 8.8
Mobile reference cell in Nomadic Pict.