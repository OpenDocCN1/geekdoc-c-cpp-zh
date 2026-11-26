![](bbox=[0.35, 0.08, 0.65, 0.2])

Figure 9.10: Novice and expert comprehension curves.

One implication of this is that for any given task, the software that is quickest for a novice to comprehend will almost certainly be different from the software that an expert can understand most quickly. In an ideal world our tools would automatically re-represent programs at different levels, so that with a click of a button we could view our code as either:

```
const hosts = links.map(a => a.href.split('://')[1].split('/')[2]).unique()
```

or:

```
hosts = []
for (each a in links) do
  temp <- attr(a, 'href').split('://')[1].split('/')[2]
  if (not (temp in hosts)) do
    hosts.append(temp)
  end
end
end
```

just as we could change the colors used for syntax highlighting or the depth to which loop bodies are indented. But today's tools don't do that, and I suspect that any tool smart enough to translate between comprehension levels automatically would also be smart enough to write the code without our help.

# 9.7 Exercises

# Tracing execution

Add a directive <span z-trace="variable"/> that prints the current value of a variable using console.error for debugging.

# Unit tests

Write unit tests for template expansion using Mocha.

# Trimming text

Modify all of the directives to take an extra optional attribute z-trim="true". If this attribute is set, leading and trailing whitespace is trimmed from the directive's expansion.