![](bbox=[0.17, 0.08, 0.23, 0.15])

Browsers don't always report their original user-agent string. User-agent switches are rarely available for nearly all web browsers. Developers are frequently concerned about this and therefore won't turn to user-agent detection, even when it's the only option, because "you can never know for sure." My advice is not to worry about user-agent spoofing. If a user is savvy enough to switch her user-agent string, then she's also savvy enough to understand that doing so might cause websites to break in unforeseen ways. If the browser identifies itself as Firefox and doesn't act like Firefox, that's not your fault. There's no point in trying to second-guess the reported user-agent string.

# Feature Detection

Looking to use a more sane approach to browser-based conditionals, developers turned to a technique called feature detection. Feature detection works by testing for a specific browser feature and using it only if present. So instead of doing something like this:

```
// Bad
if (navigator.userAgent.indexOf("MSIE 7") -> -1) {
// do something
}
```

you should do something like this:

```
// Good
if (document.getElementById) {
// do something
}
```

There is a distinction between these two approaches. The first is testing for a specific browser by name and version; the second is testing for a specific feature, namely document.getElementById. So user-agent sniffing results in knowing the exact browser and version being used (or at least the one reported by the browser) and feature detection determines whether a given object or method is available. Note that these are two completely different results.

Because feature detection doesn't rely on knowledge of which browser is being used, only on which features are available, it is trivial to ensure support in new browsers. For instance, when the DOM was young, not all browsers supported document.getElementById(), so there was a lot of code that looked like this: