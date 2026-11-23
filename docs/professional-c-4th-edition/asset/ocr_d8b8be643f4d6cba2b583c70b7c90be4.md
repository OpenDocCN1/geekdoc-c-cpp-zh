rename all the uses of that name. If you don't rename them, your names continue to convey semantics, but now they are the wrong semantics.

However, you often don't have a choice and you need to follow the guidelines of your company. The following table shows some potential prefixes.

| PREFIX | EXAMPLE NAME | LITERAL PREFIX MEANING | USAGE |
|---|---|---|---|
| m | mData | "member" | Data member within a class |
| m_ | m_data | | |
| s | sLookupTable | "static" | Static variable or data member |
| ms | msLookupTable | | |
| ms_ | ms_lookupTable | | |
| k | kMaximumLength | "konstant" (German for "constant") | A constant value. Some programmers use all uppercase names without a prefix to indicate constants. |
| b | bCompleted | "Boolean" | Designates a Boolean value |
| is | isCompleted | | |
| n | nLines | "number" | A data member that is also a counter. Because an "n" looks similar to an "m", some programmers instead use mNum as a prefix. |
| mNum | mNumLines | | |

# Hungarian Notation

Hungarian Notation is a variable and data-member–naming convention that is popular with Microsoft Windows programmers. The basic idea is that instead of using single-letter prefixes such as m, you should use more verbose prefixes to indicate additional information. The following line of code shows the use of Hungarian Notation:

```
char* pszName; // psz means "pointer to a null-terminated string"
```

The term Hungarian Notation arose from the fact that its inventor, Charles Simonyi, is Hungarian. Some also say that it accurately reflects the fact that programs using Hungarian Notation end up looking as if they were written in a foreign language. For this latter reason, some programmers tend to dislike Hungarian Notation. In this book, prefixes are used, but not Hungarian Notation. Adequately named variables don't need much additional context information besides the prefix. For example, a data member named mName says it all.

> NOTE Good names convey information about their purpose without making the code unreadable.