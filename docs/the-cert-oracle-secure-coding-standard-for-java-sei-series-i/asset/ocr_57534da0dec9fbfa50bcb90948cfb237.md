```
while ((charsRead = r.read(data, offset, data.length - offset)) {
    i = -1) {
    offset += charsRead;
    str += new String(data, offset, data.length - offset);
    if (offset >= data.length) {
        throw new IOException("Too much input");
    }
}
in.close();
return str;
}
```

# Noncompliant Code Example (Substring)

This noncompliant code example attempts to trim leading letters from the string. It fails to accomplish this task because Character.isLetter() lacks support for supplementary and combining characters [Hornig 2007].

```
// Fails for supplementary or combining characters
public static String trim_bad1(String string) {
    char ch;
    int i;
    for (i = 0; i < string.length(); i += 1) {
        ch = string.charAt(i);
        if (!Character.isLetter(ch)) {
            break;
        }
    }
    return string.substring(i);
}
```

# Noncompliant Code Example (Substring)

This noncompliant code example attempts to correct the problem by using the String.codePointAt() method, which accepts an int argument. This works for supplementary characters but fails for combining characters [Hornig 2007].