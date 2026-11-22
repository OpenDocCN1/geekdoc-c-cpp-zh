# The Plug-in

```
function HideToggle(id, CB)
{
if (id instanceof Array)
{
for (var j = 0 ; j < id.length ; ++j)
HideToggle(id[j], CB)
}
return
}

if (S(id).display != 'none') Hide(id, CB)
else Show(id, CB)
}
```