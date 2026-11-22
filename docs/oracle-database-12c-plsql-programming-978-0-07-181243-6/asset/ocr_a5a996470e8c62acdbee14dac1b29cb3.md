# Prototype 1

```
```
parse ( cursor_number   NUMBER
      , statement       {CLOB | VARCHAR2}
      , language_flag   NUMBER )
```
```

# Prototype 2

```
```
parse ( cursor_number   NUMBER
      , statement       {CLOB | VARCHAR2}
      , language_flag   NUMBER
      , edition         VARCHAR2 )
```
```

# Prototype 3

```
```
parse ( cursor_number   NUMBER
      , statement       {VARCHAR2S | VARCHAR2A}
      , language_flag   NUMBER
      , lower_bound     NUMBER
      , upper_bound     NUMBER
      , language_flag   NUMBER )
```
```

# Prototype 3

```
```
parse ( cursor_number   NUMBER
      , statement       {VARCHAR2S | VARCHAR2A}
      , language_flag   NUMBER
      , edition         VARCHAR2
      , apply_crossedition_trigger VARCHAR2
      , fire_apply_trigger   NUMBER )
```
```

# Prototype 5

```
```
parse ( cursor_number   NUMBER
      , statement       {VARCHAR2S | VARCHAR2A}
      , language_flag   NUMBER
      , lower_bound     NUMBER
      , upper_bound     NUMBER
      , language_flag   NUMBER
      , edition         VARCHAR2 )
```
```

# Prototype 6

```
```
parse ( cursor_number   NUMBER
      , statement       {CLOB | VARCHAR2 }
      , language_flag   NUMBER
      , edition         VARCHAR2
      , apply_crossedition_trigger VARCHAR2
      , fire_apply_trigger   BOOLEAN
      , schema          VARCHAR2 )
```
```