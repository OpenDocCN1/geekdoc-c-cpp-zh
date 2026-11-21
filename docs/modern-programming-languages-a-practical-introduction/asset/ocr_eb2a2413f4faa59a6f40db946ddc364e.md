```
if (format == HEX) {
    if (!(s.startsWith("0x")))
        return "Hex strings must start with \\"0x\\".\\n";
    int i = 2;
    while (i < s.length()) {
        char c = s.charAt(i);
        if (((c >= '0' && c <= '9') ||
            ((c >= 'a' && c <= 'f') ||
            (c >= 'A' && c <= 'F'))))
            return "Hex digits are 0..9 and A..F" +
                " (or a..f).";
        i++;
    }
    value = (int) Long.parseLong(s.substring(2), 16);
} else if (format == PLAIN) {
    boolean negative = false;
    if (s.charAt(0) == '-') {
        negative = true;
        s = s.substring(1);
    } else if (s.charAt(0) < '0' || s.charAt(0) > '9')
        return "First char must be a decimal digit" +
            " or a minus sign.";
    int i = 0;
    while (i < s.length()) {
        char c = s.charAt(i);
        if (!(c >= '0' && c <= '9'))
            return "Decimal digits must be 0..9";
        i++;
    }
    value = Integer.parseInt(s);
    if (negative) value = -value;
} else {
    if (s.charAt(0) != '0')
        return "Octal requires a leading zero.";
    int i = 0;
    while (i < s.length()) {
        char c = s.charAt(i);
        if (!(c >= '0' && c <= '7'))
            return "Octal digits must be 0..7";
        i++;
    }
    value = (int) Long.parseLong(s, 8);
    return "";
}
}
```