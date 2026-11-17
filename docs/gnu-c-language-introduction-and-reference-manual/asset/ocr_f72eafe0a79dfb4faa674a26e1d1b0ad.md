```
#line linenum
```

linenum is a non-negative decimal integer constant. It specifies the line number that should be reported for the following line of input. Subsequent lines are counted from linenum.

```
#line linenum filename
```

linenum is the same as for the first form, and has the same effect. In addition, filename is a string constant that specifies the source file name. Subsequent source lines are recorded as coming from that file, until something else happens to change that. filename is interpreted according to the normal rules for a string constant. Backslash escapes are interpreted, in contrast to #include.

```
#line anything else
```

anything else is checked for macro calls, which are expanded. The result should match one of the above two forms.

#line directives alter the results of the __FILE__ and __LINE__ symbols from that point on. See Section 26.5.7 [Predefined Macros], page 174.

# 26.9 Null Directive

The null directive consists of a # followed by a newline, with only whitespace and comments in between. It has no effect on the output of the compiler.