```
if (isFunc)
{
    comment += = "// Returns: A " +
    returnType +
    "[insert return value description here]";
}

comment += "\r\n";
comment += "\r\n";
comment += "\r\n";
comment += "// Parameters:";
comment += "\r\n";

for (int i = 0; i <= parameters.GetUpperBound(0); i++)
{
    comment += "// ";
    comment += parameters[i];
    comment += ": [insert parameter description here]";
    comment += "\r\n";
}

comment += "//###############################################\r\n";

return comment;
```