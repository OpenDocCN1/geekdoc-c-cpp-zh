```
for (let i = 0; i < ms.length; i++) {
 console.log( ms[i] );
 const w = await pWait( ms[i] );
 console.log( `waited $ { w }ms` );
 totalWait += w;
}
console.log(`total wait time: ${ totalWait }ms`);
```

The result is pictured below.

![](bbox=[0.113, 0.302, 0.755, 0.532])

# Exercises

Write a small application that fetches three random questions from the Open Trivia Database using the following REST URL requests:

+   - General knowledge:
+   https://opentdb.com/api.php?type=multiple&amount=1&category=9
+   - Computers:
+   https://opentdb.com/api.php?type=multiple&amount=1&category=18
+   - Gadgets:
+   https://opentdb.com/api.php?type=multiple&amount=1&category=30