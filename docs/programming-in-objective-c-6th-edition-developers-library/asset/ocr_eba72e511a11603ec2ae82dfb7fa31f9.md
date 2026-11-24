```
id currentObject;
...
if ( [currentObject conformsToProtocol: @protocol (Drawing)] == YES)
{
    // Send currentObject paint, erase and/or outline msgs
    ...
}
```