+   - ## [49] 49 50 51 52 53 54 55 56 57 58 59 60
+   - ## [61] 61 62 63 64 65 66 67 68 69 70 71 72
+   - ## [73] 73 74 75 76 77 78 79 80 81 82 83 84
+   - ## [85] 85 86 87 88 89 90 91 92 93 94 95 96
+   - ## [97] 97 98 99 100

Below is the full source Rmd document that includes the JavaScript code to find output blocks, and wrap them into the `<details>` tags.

```
```
---
title: Use the `<details>` disclosure element
output: html_document
---
```
```

We show text output inside the `<details>` tags in this example. We used JavaScript to wrap text output blocks in ``. The JavaScript code needs to be executed at the end of this document, so it is placed at the end. Below is a testing code chunk:

```
```
```{r}
1:100
```
```
```

The actual JavaScript code is below.

```
```
```{js, echo=FALSE}
(function() {
 var codes = document.querySelectorAll('pre:not([class])');
 var code, i, d, s, p;
 for (i = 0; i < codes.length; i++) {
   code = codes[i];
   p = code.parentNode;
   d = document.createElement('details');
   s = document.createElement('summary');
   s.innerText = 'Details';
   // <details><summary>Details</summary></details>
   d.appendChild(s);
   // move the code into <details>
   p.replaceChild(d, code);
   d.appendChild(code);
 }
})();
```
```
```

You may try to adapt the JavaScript code above to your own need. The key is to find out the elements to be wrapped into <details>: