
```
while ((charsRead = r.read(data, offset, data.length - offset)) != -1) {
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

### Noncompliant Code Example (Substring)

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

### Noncompliant Code Example (Substring)

This noncompliant code example attempts to correct the problem by using the String.codePointAt() method, which accepts an int argument. This works for supplementary characters but fails for combining characters [Hornig 2007].

```
// Fails for combining characters
public static String trim_bad2(String string) {
  int ch;
  int i;
  for (i = 0; i < string.length(); i += Character.charCount(ch)) {
    ch = string.codePointAt(i);
    if (!Character.isLetter(ch)) {
      break;
    }
  }
  return string.substring(i);
}
```

### Compliant Solution (Substring)

This compliant solution works both for supplementary and for combining characters [Hornig 2007]. According to the Java API [API 2006] class java.text.BreakIterator documentation:

The BreakIterator class implements methods for finding the location of boundaries in text. Instances of BreakIterator maintain a current position and scan over text returning the index of characters where boundaries occur.

The boundaries returned may be those of supplementary characters, combining character sequences, or ligature clusters. For example, an accented character might be stored as a base character and a diacritical mark.

```
public static String trim_good(String string) {
  BreakIterator iter = BreakIterator.getCharacterInstance();
  iter.setText(string);
  int i;
  for (i = iter.first(); i != BreakIterator.DONE; i = iter.next()) {
    int ch = string.codePointAt(i);
    if (!Character.isLetter(ch)) {
      break;
    }
  }
  // Reached first or last text boundary
  if (i == BreakIterator.DONE) {
    // The input was either blank or had only (leading) letters
    return "";
  } else {
    return string.substring(i);
  }
}
```

To perform locale-sensitive String comparisons for searching and sorting, use the java.text.Collator class.

### Risk Assessment

Failure to correctly account for supplementary and combining characters can lead to unexpected behavior.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
|---|---|---|---|---|---|
| IDS10-J | low | unlikely | medium | P2 | L3 |

### Bibliography

- [API 2006] Classes Character and BreakIterator
- [Hornig 2007] Problem Areas: Characters

## IDS11-J. Eliminate noncharacter code points before validation

In some versions prior to Unicode 5.2, conformance clause C7 allows the deletion of noncharacter code points. For example, conformance clause C7 from Unicode 5.1 states [Unicode 2007]:

> C7. When a process purports not to modify the interpretation of a valid coded character sequence, it shall make no change to that coded character sequence other than the possible replacement of character sequences by their canonical-equivalent sequences or the deletion of noncharacter code points.

According to the Unicode Technical Report #36, Unicode Security Considerations [Davis 2008b], Section 3.5, “Deletion of Noncharacters”:

Whenever a character is invisibly deleted (instead of replaced), such as in this older version of C7, it may cause a security problem. The issue is the following: A gateway might be checking for a sensitive sequence of characters, say “delete.” If what is passed in is “deXlete,” where X is a noncharacter, the gateway lets it through. The sequence “deXlete” may be in and of itself harmless. However, suppose that later on, past the gateway, an internal process invisibly deletes the X. In that case, the sensitive sequence of characters is formed, and can lead to a security breach.

Any string modifications, including the removal or replacement of noncharacter code points, must be performed before any validation of the string is performed.

### Noncompliant Code Example

This noncompliant code example accepts only valid ASCII characters and deletes any non-ASCII characters. It also checks for the existence of a <script> tag.

Input validation is being performed before the deletion of non-ASCII characters. Consequently, an attacker can disguise a <script> tag and bypass the validation checks.

```
// "\uFEFF" is a non-character code point
String s = "<scr" + "\uFEFF" + "ipt>";
s = Normalizer.normalize(s, Form.NFKC);
// Input validation
Pattern pattern = Pattern.compile("<script>");
Matcher matcher = pattern.matcher(s);
if (matcher.find()) {
    System.out.println("Found black listed tag");
} else {
// ...
}
// Deletes all non-valid characters
s = s.replaceAll("\\p{ASCII}", "");
// s now contains "<script>"
```

### Compliant Solution

This compliant solution replaces the unknown or unrepresentable character with Unicode sequence \uFFFD, which is reserved to denote this condition. It also does this replacement before doing any other sanitation, in particular, checking for <script>. This ensures that malicious input cannot bypass filters.

```
String s = "<scr" + "\uFEFF" + "ipt>";
s = Normalizer.normalize(s, Form.NFKC);
// Replaces all non-valid characters with unicode U+FFFD
s = s.replaceAll("\\p{ASCII}", "\uFFFD");
Pattern pattern = Pattern.compile("<script>");
Matcher matcher = pattern.matcher(s);
if (matcher.find()) {
    System.out.println("Found blacklisted tag");
} else {
// ...
}
```

According to the Unicode Technical Report #36, Unicode Security Considerations [Davis 2008b], “U+FFFD is usually unproblematic, because it is designed expressly for this kind of purpose. That is, because it doesn’t have syntactic meaning in programming languages or structured data, it will typically just cause a failure in parsing. Where the output character set is not Unicode, though, this character may not be available.”

### Risk Assessment

Deleting noncharacter code points can allow malicious input to bypass validation checks.

| Rule | Severity | Likelihood | Remediation Cost | Priority | Level |
| :--- | :--- | :--- | :--- | :--- | :--- |
| IDS11-J | high | probable | medium | P1 | L1 |

### Related Guidelines

MITRE CWE CWE-182. Collapse of data into unsafe value

### Bibliography

- [API 2006]
- [Davis 2008b] 3.5, Deletion of Noncharacters
- [Weber 2009] Handling the Unexpected: Character-Deletion
- [Unicode 2007]
- [Unicode 2011]

## IDS12-J. Perform lossless conversion of String data between differing character encodings

Performing conversions of String objects between different character encodings may result in loss of data.

According to the Java API [API 2006], String.getBytes(Charset) method documentation:

> This method always replaces malformed-input and unmappable-character sequences with this charset's default replacement byte array.

When a String must be converted to bytes, for example, for writing to a file, and the string might contain unmappable character sequences, proper character encoding must be performed.

### Noncompliant Code Example

This noncompliant code example [Hornig 2007] corrupts the data when string contains characters that are not representable in the specified charset.

```
// Corrupts data on errors
public static byte[] toCodePage_bad(String charset, String string)
    throws UnsupportedEncodingException {
    return string.getBytes(charset);
}

// Fails to detect corrupt data
public static String fromCodePage_bad(String charset, byte[] bytes)
    throws UnsupportedEncodingException {
    return new String(bytes, charset);
}
```

### Compliant Solution

The java.nio.charset.CharsetEncoder class can transform a sequence of 16-bit Unicode characters into a sequence of bytes in a specific Charset, while the java.nio.charset.CharacterDecoder class can reverse the procedure [API 2006]. Also see rule FIO11-J for more information.

This compliant solution [Hornig 2007] uses the CharsetEncoder and CharsetDecoder classes to handle encoding conversions.

```
public static byte[] toCodePage_good(String charset, String string)
    throws IOException {
    Charset cs = Charset.forName(charset);
    CharsetEncoder coder = cs.newEncoder();
    ByteBuffer bytebuf = coder.encode(CharBuffer.wrap(string));
    byte[] bytes = new byte[bytebuf.limit()];
    bytebuf.get(bytes);
    return bytes;
}

public static String fromCodePage_good(String charset, byte[] bytes)
    throws CharacterCodingException {
    Charset cs = Charset.forName(charset);
    CharsetDecoder coder = cs.newDecoder();
    CharBuffer charbuf = coder.decode(ByteBuffer.wrap(bytes));
    return charbuf.toString();
}
```
