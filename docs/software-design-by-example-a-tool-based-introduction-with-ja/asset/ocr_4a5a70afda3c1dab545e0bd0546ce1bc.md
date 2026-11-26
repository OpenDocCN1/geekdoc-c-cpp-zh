```
{
    "type": "Program",
    "start": 0,
    "end": 11,
    "loc": {
        "start": {
            "line": 1,
            "column": 0
        },
        "end": {
            ...
        }
    },
    "body": [
        {
            "value": 0,
            "raw": "0"
        }
    ],
    "kind": "const"
],
    "sourceType": "script"
}
```

![](bbox=[0.335, 0.395, 0.665, 0.715])

# Figure 14.1: The parse tree of a simple program.

Acorn's output is in Esprima4 format (so-called because it was originally defined by a tool with that name). The format's specification is very detailed, but we can usually figure out most of what we need by inspection. For example, here is the output for a 15-line program:

```
import acorn from 'acorn'

const program = 'const value = 2'
```

4https://esprima.org/