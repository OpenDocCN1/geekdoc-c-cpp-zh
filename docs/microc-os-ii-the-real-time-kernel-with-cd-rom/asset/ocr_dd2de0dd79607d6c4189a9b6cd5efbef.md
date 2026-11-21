# Event Flag Management

# (Chapter 9)

![](bbox=[0.215, 0.155, 0.735, 0.285])

# Function Prototypes

```
OS_FLAGS            OSFlagAccept(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       wait_type,
                         INT8U       *err);
```

```
OS_FLAG_GRP   *OSFlagCreate(OS_FLAGS flags,
                             INT8U    *err);
```

```
OS_FLAG_GRP   *OSFlagDel(OS_FLAG_GRP *pgrp,
                          INT8U       opt,
                          INT8U       *err);
```

```
OS_FLAGS      OSFlagPend(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       wait_type,
                         INT16U      timeout,
                         INT8U       *err);
```

```
OS_FLAGS      OSFlagPost(OS_FLAG_GRP *pgrp,
                         OS_FLAGS    flags,
                         INT8U       operation,
                         INT8U       *err);
```

```
OS_FLAGS      OSFlagQuery(OS_FLAG_GRP *pgrp,
                          INT8U       *err);
```

# OSFlagDel() opt Argument

| OS_DEL_NO_PEND | // Delete only if no task pending |
| OS_DEL_ALWAYS | // Always delete |