+   string literal consists of optional prefix followed by zero or more characters enclosed in double quotes

+   string literal has character array type

+   type of string literal determined by prefix (or lack thereof) as follows:

| Prefix | Literal | Type |
|---|---|---|
| None | narrow | `const char[]` |
| u8 | UTF-8 | `const char[]` |
| u | UTF-16 | `const char16_t[]` |
| U | UTF-32 | `const char32_t[]` |
| L | wide | `const wchar_t[]` |

+   examples of string literals:
+   "Hello, World!\n"
+   "123"
+   "ABCDEFG"

+   adjacent string literals are concatenated (e.g., "Hel" "lo" equivalent to "Hello")

+   string literals implicitly terminated by null character (i.e., '\0')

+   so, for example, "Hi" means 'H' followed by 'i' followed by '\0'