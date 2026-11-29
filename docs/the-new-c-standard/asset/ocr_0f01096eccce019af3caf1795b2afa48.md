![](bbox=[0.2, 0.05, 0.75, 0.25])

Figure 1854.1: Number of lines containing a preprocessing directive starting at a given indentation from the start of the line (i.e., amount of white space before the first # on a line, with the tab character treated as eight space characters). Based on the visible form of .c and .h files.

The directive:

```
#ident "version X.Y"
```

is used by a number of translators to include version control information in the source code that is also written out to the generated object file. A common technique is to use a sequence of characters, within the string literal, that are recognized by a source code control system (and which can be updated when a new version is checked in)

The matching directives #version/#endversion are available in a Bell-Labs translator. It is claimed[61] that developers were 40% more productive when using a version sensitive editor on a multi-million line project having many versions (developed over two decades by more than 5,000 developers).

The Plan 9 C compiler intentionally lacks support for the #if directive.[1106]

# Coding Guidelines

While lines containing non-preprocessing directives are often visually indented (see Figure 1854.1) developers do not generally indent preprocessing directives (see Figure 1854.1). One possible reason for this difference is that indentation of preprocessing directives may not provide a visual edge for readers to run their eyes along (e.g., the visible source between conditional inclusion directives may be statements from the C language whose indentation is driven by factors unrelated to preprocessing; that is there are two indentation schemes operating over the same section of source).

In over 90% of preprocessing directives the # character appears at the start of the line. Given that preprocessing directives are usually scattered throughout the source this indentation strategy allows them to generally standout from the surrounding statements.

In general both the #include and #define directives appear at the start of a source file (see Figure 1854.2). By their nature the #if directives are localized at the point when a conditional decision needs to be made.