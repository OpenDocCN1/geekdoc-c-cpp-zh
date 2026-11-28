```
object IEnumerator.Current {
    get { return _current; }
}

public bool MoveNext() {
    switch (_state) {
        case 1: goto _state1;
        case 2: goto _state2;
    }
    i = _this.count - 1;
_loop:
    if (i < 0) goto _state2;
    _current = _this.items[i];
    result = 1;
    return true;
_state1:
    --i;
    goto _loop;
_state2:
    state = 2;
    return false;
}

public void Dispose() {
    _state = 2;
}

void IEnumerator.Reset() {
    throw new NotSupportedException();
}
}
}
```

In the preceding translation, the code in the iterator block is turned into a state machine and placed in the MoveNext method of the enumerator class. Furthermore, the local variable i is turned into a field in the enumerator object so it can continue to exist across invocations of MoveNext.

The following example prints a simple multiplication table of the integers 1 through 10. The FromTo method in the example returns an enumerable object and is implemented using an iterator.

```
using System;
using System.Collections.Generic;
class Test
{
    static IEnumerable<int> FromTo(int from, int to)
    {
        while (from <= to) yield return from++;
    }
}
```